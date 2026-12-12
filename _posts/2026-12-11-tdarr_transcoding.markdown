---
layout: post
title: "Tdarr Transcoding"
subtitle: "saving media library space"
date: 2026-12-11
background: /img/headers/morning_glory.jpg
comments: true
published: true
---

After offloading Immich's machine learning jobs to my Windows 11 gaming PC (`galadriel`), the NVIDIA RTX 3070 Ti still had plenty of idle headroom—especially its dedicated 7th-gen NVENC video encode/decode engines. Meanwhile, my Unraid media server (`aragorn`) had accumulated several terabytes of older H.264 movies and TV episodes that were taking up far more array space than necessary.

Rather than running slow software transcodes on Unraid's CPU, I set up [Tdarr](https://tdarr.io/) in a distributed Server + Node configuration. The Tdarr Server runs in Docker on Unraid to scan the library and manage the queue, while a native Windows Tdarr Node on `galadriel` pulls files over SMB, re-encodes non-HEVC video to H.265/HEVC using NVENC, and writes the smaller files back to Unraid.

### 1. Deploying Tdarr Server on Unraid

On `aragorn`, I installed the official `ghcr.io/haveagitgat/tdarr` container via Community Applications with the internal node disabled (`internalNode=false`) since Unraid has no discrete GPU.

The key container settings and path mappings were:

* **Server IP (`serverIP`):** `192.168.1.129` (ports `8265` for the Web UI and `8266` for node communication)
* **Internal Node (`internalNode`):** `false`
* **Media Library (`/mnt/media`):** `/mnt/user/data/media`
* **Transcode Cache (`/temp`):** `/mnt/disks/machinaris/tdarr` (pointing `/temp` to an Unassigned Devices disk keeps intermediate server-side cache activity off the main parity array)

### 2. Mapping the Unraid Share and Installing the Windows Node

To keep my gaming PC's smaller `C:` system drive clean, everything for the Windows worker went onto `D:\tdarr`.

First, I mounted the Unraid media folder to a persistent drive letter (`M:`) on Windows so the node could read and replace files directly over SMB:

```powershell
net use M: \\aragorn.lan\data\media /persistent:yes

```

Next, I created a local transcode cache directory on `D:` and downloaded the `Tdarr_Node` Windows x64 archive matching the server version (`3.12.00`):

```powershell
mkdir D:\tdarr\transcode_cache -Force
cd D:\tdarr
Invoke-WebRequest -Uri "[https://storage.tdarr.io/versions/3.12.00/win32_x64/Tdarr_Node.zip](https://storage.tdarr.io/versions/3.12.00/win32_x64/Tdarr_Node.zip)" -OutFile "Tdarr_Node.zip"
Expand-Archive -Path .\Tdarr_Node.zip -DestinationPath D:\tdarr\Tdarr_Node -Force

```

### 3. Configuring `Tdarr_Node_Config.json`

Tdarr v3+ requires an API key from the server (found under **Tools → API Keys** in the Web UI) and relies on `pathTranslators` to map Unraid's Linux container paths to Windows drive letters.

One subtle Windows gotcha: PowerShell's `Set-Content -Encoding UTF8` writes a UTF-8 Byte Order Mark (BOM) that causes `Tdarr_Node.exe` to reject the JSON file and silently fall back to `127.0.0.1:8266`. Writing the file with `[System.IO.File]::WriteAllText` using `UTF8Encoding $false` avoids the BOM cleanly:

```powershell
$json = @'
{
  "nodeName": "Galadriel-3070Ti",
  "serverIP": "192.168.1.129",
  "serverPort": "8266",
  "apiKey": "<YOUR_TDARR_API_KEY>",
  "handbrakePath": "",
  "ffmpegPath": "",
  "mkvpropeditPath": "",
  "pathTranslators": [
    {
      "server": "/mnt/media",
      "node": "M:"
    },
    {
      "server": "/temp",
      "node": "D:/tdarr/transcode_cache"
    }
  ],
  "platform_arch_is_arm": false
}
'@
[System.IO.File]::WriteAllText("D:\tdarr\configs\Tdarr_Node_Config.json", $json, (New-Object System.Text.UTF8Encoding $false))

```

Launching `D:\tdarr\Tdarr_Node\Tdarr_Node.exe` spawns the background worker, and adding a shortcut to `shell:startup` ensures it comes back automatically after a Windows reboot.

### 4. Configuring the NVENC Flow and GPU Workers

In the Tdarr Web UI (`http://192.168.1.129:8265`), I configured three pieces to put the 3070 Ti to work:

1. **Node Workers:** Under **Nodes → Galadriel-3070Ti**, I enabled **2** concurrent **Transcode GPU** workers and left **Transcode CPU** at **0** so the gaming PC's CPU stays quiet.
2. **Transcode Flow:** Under **Flows**, I started from the built-in FFmpeg Command flow template, which checks if a file is already `hevc` (skipping existing H.265/4K releases) and remuxes/encodes everything else into `.mkv`. In the **Set Video Encoder** block, I verified **Output Codec** was set to `hevc`, **FFmpeg Quality** to `25`, **Hardware Encoding** and **Hardware Decoding** enabled, and **Force Encoding** disabled.
3. **Libraries & Staging:** I created libraries pointing to `/mnt/media/movies` and `/mnt/media/tv` with `/temp` as the transcode cache, attached the NVENC flow, and left **Auto accept successful transcodes** unchecked initially.

Then I kicked off the scan and saw the Nvidia GPU on the worker spin up: 

<img src="/img/posts/tdarr_transcoding_usage.png" class="img-fluid" /> 

### Results

With a library scan kicked off, Task Manager showed the RTX 3070 Ti's **Video Encode** engine pinned at 100% and **Video Decode** around 56% while holding a cool 44 °C. Leaving auto-accept unchecked at first made it easy to inspect the initial converted `.mkv` files inside `D:\tdarr\transcode_cache` and verify playback and compression ratios before flipping on **Auto accept successful transcodes** to let the pipeline reclaim array space unattended.

<img src="/img/posts/tdarr_transcoding_progress.png" class="img-fluid" /> 

