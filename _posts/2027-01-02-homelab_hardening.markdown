---
layout: post
title: "Homelab Hardening"
subtitle: "securing the homefront"
date: 2027-01-02
background: /img/headers/2025_kimberley_newyear.jpg
comments: true
published: true
---

Welcome to late 2026! AI vulnerability scanning is running rampant across the Internet, forcing businesses to rapidly patch all their connected systems.  Not weekly/monthly as before, but now hourly/daily... even requiring entire sites and services to be taken offline for long periods, as now downtime takes a back seat to hacking fears.  Busy at work, I decided to take a bit of my holidays to significantly harden the security of my home network and the services I provide to friends and family.

<img src="/img/posts/homelab_hardening_services.png" class="img-fluid" /> 

## Raising the Drawbridge

Once you have real firewall visibility into your network, it is hard to unsee how much background noise hits a home IP every day. Automated scanners constantly probe common ports and reverse-proxy paths looking for anything exposed to the public internet. While authentication layers like Organizr and Plex (MFA) help, the simplest way to shrink that attack surface is to stop exposing internal admin and media-management interfaces to the internet altogether.

To tighten down my SWAG (Nginx) reverse proxy setup, I shifted away from public-facing access for sensitive endpoints and restricted them strictly to traffic originating from my local LAN or my Tailscale tailnet. That way, everything still works seamlessly on home devices and over Tailscale when I'm away, while random internet traffic gets dropped at the proxy with a `403 Forbidden`.

The cleanest way to do this in SWAG is to define a small reusable snippet—say, `/config/nginx/internal-only.conf`—that allows only your private LAN subnets and the Tailscale CGNAT range (`100.64.0.0/10`), then denies everything else:

```nginx
# /config/nginx/internal-only.conf
# Allow local LAN (adjust subnets to match your VLANs)
allow 192.168.1.0/24;
allow 10.0.0.0/8;

# Allow Tailscale tailnet (CGNAT range)
allow 100.64.0.0/10;

# Deny all other traffic
deny all;
```

From there, locking down any proxied service or Organizr location block is just a single include line inside its Nginx server or location block:

```
location / {
    include /config/nginx/internal-only.conf;
    include /config/nginx/proxy.conf;
    # ... existing proxy_pass settings ...
}
```

After saving the changes, validate the Nginx syntax and reload SWAG without dropping existing connections:

```
docker exec swag nginx -t && docker exec swag nginx -s reload
```

If you use Organizr in front of multiple services, you can apply the same internal-only.conf snippet at the reverse-proxy level for any backend that doesn't genuinely need to be reachable from the open web. Between zone-based firewall rules on the router and LAN/Tailscale-only allowlists in SWAG, the public surface stays minimal—and you don't have to sacrifice convenience when accessing things remotely over your tailnet.

### Region Blocking

Add in region blocking at the router by dropping incoming connections from selected countries and defenses are significantly hardened on the perimeter:

<img src="/img/posts/homelab_hardening_unifi_region_blocking.png" class="img-fluid" /> 

## Increased Vigilance

Shrinking the external attack surface is only half the story. The other half is knowing what is actually happening *inside* the network—across the router, the Unraid server, and the Windows and Linux machines sitting behind it. Historically, logs lived in a dozen different places: Docker stdout on one host, `journald` on another, Windows Event Viewer on a third, and local files on the router that nobody reads until something breaks.

To fix that, I centralized everything through a **`syslog-ng`** collector running on Unraid and fed the combined stream into **LogShed**. Instead of SSH-ing into individual boxes to chase down an error or wondering whether a firewall rule is quietly dropping traffic, every host ships its events to one searchable place in real time.

Each platform sends its logs a little differently, but they all converge on the same port `514` pipeline:

* **Router / Firewall:** High-level CEF activity logs from the UI, paired with a lightweight `systemd` forwarder tailing kernel-level firewall drops (`/var/log/ulog/syslogemu.log`) so blocked probes actually make it off the router.
* **Unraid & Docker:** Host syslog and container logs routed through `syslog-ng` so service health, restarts, and unexpected exit codes sit right alongside network events.
* **Linux hosts:** Standard `systemd`/`rsyslog` forwarding for `auth`, `kern`, and failing service units—handy for catching things like a broken SSL helper or a flaky daemon before it becomes an outage.
* **Windows machines:** Lightweight Event Log forwarding (e.g., via NXLog or a similar syslog shipper) to capture failed logins, service crashes, and security events without opening Event Viewer on each PC.

A typical minimalist `rsyslog` drop-in on a Linux box to send everything to the central collector looks like this:

```conf
# /etc/rsyslog.d/90-central-syslog.conf
*.* @<syslog-server-ip>:514
```

Once everything is landing in LogShed, the payoff is immediate. You get a single live console to filter by host, severity, or container—making it easy to spot a rogue WARN from a failing systemd unit or verify that a newly tightened firewall rule is behaving. Even better, having structured, centralized logs makes it straightforward to hand the day's anomalies off to an automated summary rather than manually skimming thousands of lines every morning.

<img src="/img/posts/homelab_hardening_logshed.png" class="img-fluid" /> 

## Watching the Gate with FireSight and `syslog-ng`

While LogShed is great for general system and container logs across the homelab, firewall drops deserve a dedicated view. To turn raw router logs into something readable at a glance—charts of blocked events, flagged external IPs, and rule hits—I paired **`syslog-ng`** on Unraid with **FireSight**.

The pipeline itself is straightforward: the UniFi router sends syslog traffic over UDP port `514` to the central `syslog-ng` container on Unraid, which handles ingestion and fans the stream out to FireSight (and LogShed). FireSight then parses, indexes, and visualizes the firewall activity on its web dashboard.

### The UniFi Logging Catch

Enabling **Activity Logging (Syslog) → SIEM Server** in the UniFi UI works out of the box for high-level CEF (`unifi-cef`) events like Wi-Fi roaming, device changes, and admin audit actions. However, even after enabling **Syslog Logging** on individual **Block** rules in the Policy Table, packet-level firewall drops don't automatically leave the router through that stream.

Instead, UniFi writes kernel-level drops via `ulogd2` directly to `/var/log/ulog/syslogemu.log`. To get those entries into FireSight without turning on resource-heavy Intrusion Prevention (IPS) on the gateway, I added a lightweight `systemd` service on the router to tail that log file and forward new lines to the `syslog-ng` server:

```ini
# /etc/systemd/system/firesight-ulog-forwarder.service
[Unit]
Description=Forward UniFi ulogd firewall logs to FireSight
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
ExecStart=/bin/sh -c 'exec tail -F -n 0 /var/log/ulog/syslogemu.log | while IFS= read -r line; do logger -n <syslog-server-ip> -P 514 -t <router-hostname> "$line"; done'
Restart=always
RestartSec=5

[Install]
WantedBy=multi-user.target
```

Enabling it takes just two commands:

```
systemctl daemon-reload
systemctl enable --now firesight-ulog-forwarder.service
```

The overhead is negligible—under 2 MB of RAM and minimal CPU—and it survives reboots cleanly. (One caveat: major UniFi OS firmware updates can clear custom unit files in /etc/systemd/system/, so it's worth keeping a copy of the snippet handy to re-apply after upgrades.)

### The Payoff
Once that forwarder went live, FireSight immediately lit up. Instead of staring at empty charts and a handful of Wi-Fi roaming messages, the dashboard started tracking hundreds of blocked WAN probes, flagging suspicious external IPs, and indexing every rule drop cleanly—all while keeping the router's own CPU and memory headroom intact. Combined with syslog-ng feeding LogShed, the homelab finally has both broad system visibility and focused perimeter monitoring in one place.

<img src="/img/posts/homelab_hardening_firesight.png" class="img-fluid" /> 

## Intelligent Monitoring

Collecting every log line across a home network solves the visibility problem, but it quickly creates a new one: volume. Nobody wants to start their morning by clicking through thousands of routine Docker health checks, kernel notices, and blocked port scans just to spot the one genuine anomaly that matters.

To turn that firehose into something actionable—without sending private LAN logs off to a cloud AI provider—I put an idle **AMD Radeon RX 6750 XT (12 GB VRAM)** inside my son's gaming PC to work. Using **Unsloth Desktop**, I run **`Qwen 3.5:9B`** locally with a 4-bit quantization (`Q4_K_M`), which fits comfortably in roughly 8 GB of VRAM and generates at a brisk ~40+ tokens/second. Because the inference runs entirely on the local GPU, nothing leaves the network and the cost per daily briefing is zero.

The glue that makes this genuinely useful is **LogShed's built-in MCP (Model Context Protocol) server**. Instead of manually exporting CSVs or stuffing giant raw log files into a prompt, the local model connects straight to LogShed through a scoped, read-only Bearer token and queries only what it needs—filtering by time window, severity, host, or search term on the fly.

In Open-WebUI, this requires creating a custom model to combine Qwen with the LogShed MCP:

<img src="/img/posts/homelab_hardening_custom_model.png" class="img-fluid" /> 

Every day, an automated prompt asks the model to sweep the last 24 hours of LAN activity and surface anything worth a second look:

* **Firewall & perimeter spikes:** Unusual bursts of blocked WAN probes, repeated hits from a single external IP, or any unexpected blocks between internal VLANs.
* **Host & service health:** Repeated `WARN` / `ERROR` lines, crashing `systemd` units, or Docker containers stuck in restart loops.
* **Authentication & access anomalies:** Failed logins or unexpected configuration changes across Linux, Windows, and router logs.
* **Quiet-but-weird patterns:** Sources that suddenly stopped checking in or spiked sharply compared to normal chatter.

<img src="/img/posts/homelab_hardening_automation.png" class="img-fluid" /> 

Even with a modest 9B model, pairing `Qwen 3.5:9B` with MCP tool calls works remarkably well because LogShed handles the heavy lifting—SQLite full-text search and filtering—while the LLM focuses purely on summarizing the results and flagging outliers. What used to require digging through four different tools and dashboards now arrives as a concise morning briefing that points straight to anything that deserves investigation.

<img src="/img/posts/homelab_hardening_daily_summary.png" class="img-fluid" />

## Conclusion

Tightening down a homelab doesn't have to mean sacrificing convenience or paying for heavyweight enterprise tooling. By restricting sensitive reverse-proxy routes to the local LAN and Tailscale, centralizing logs across the router, Unraid, Linux, and Windows via `syslog-ng` and LogShed, surfacing firewall drops in FireSight without bogging down the gateway, and handing the daily triage off to a local `Qwen 3.5:9B` model over MCP, the entire network ends up both smaller in exposed surface and far easier to keep an eye on. Everything stays private, runs on hardware already sitting in the house, and turns noisy raw logs into a quiet, actionable morning briefing.



### More in this series...
* [Private Media Server](/2018/01/19/private_media_server) - The original home server from 2018 - Gandalf.
* [LLMs on Old Hardware](/2026/04/07/llms_old_hardware) - The challenge of running LLMs on years-old GPUs.
