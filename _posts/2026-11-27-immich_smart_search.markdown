---
layout: post
title: "Immich Smart Search"
subtitle: "work that local gpu"
date: 2026-11-27
background: /img/headers/glacier_stmary_falls.jpg
comments: true
published: true
---

Like many self-hosters, I have a Windows 11 gaming PC sitting on my home network with an NVIDIA RTX 3070 Ti (8GB VRAM) that spends most of its week idling. Meanwhile, my main Unraid server (`aragorn`) handles storage and media duties well enough, though it lacks a modern discrete GPU. Rather than letting the 3070 Ti gather dust between gaming sessions—or paying the power and hardware cost of adding another GPU to my Unraid box—I decided to put it to work as a dedicated remote machine learning worker for [Immich](https://immich.app/).

Immich makes this straightforward by decoupling its `immich-machine-learning` service from the main server stack. Whenever new photos are uploaded from phones on the LAN, the main server sends thumbnails over HTTP to the remote worker for CLIP Smart Search embeddings, facial recognition, and OCR, keeping the storage server cool while processing batches in milliseconds.

Here is how I set up the remote worker on Windows 11 while keeping the entire Docker footprint off my smaller `C:` system drive.

### Relocating Docker Desktop and WSL 2 Storage to `D:`

On a gaming rig with a modest `C:` SSD and a larger secondary `D:` drive, the default Docker Desktop installation can quickly eat into OS headroom. The `immich-machine-learning` CUDA container image alone unpacks to roughly 6–8 GB, plus another couple of gigabytes once CLIP and facial recognition weights are cached.

To keep `C:` untouched, I installed Docker Desktop directly onto `D:` from an Administrator PowerShell prompt using the `--installation-dir` and `--wsl-default-data-root` flags:

```powershell
Start-Process -Wait -FilePath ".\Docker Desktop Installer.exe" -ArgumentList "install --accept-license --installation-dir=D:\Docker\app --wsl-default-data-root=D:\Docker\data"

```

After verifying the Windows NVIDIA driver was up to date (545+ for CUDA 12.3 support), I confirmed WSL 2 GPU passthrough was working with a quick `nvidia-smi` container test:

```powershell
docker run --rm --gpus all nvidia/cuda:12.3.1-base-ubuntu22.04 nvidia-smi

```

With the RTX 3070 Ti showing up in the output, no separate CUDA toolkit installation inside WSL was necessary.

### Deploying the Immich ML Container

Next, I created a dedicated directory and model cache folder on `D:` (`D:\immich-ml\cache`) so the downloaded HuggingFace and ONNX weights sit on a standard bind mount rather than buried inside a virtual disk.

In `D:\immich-ml\.env`, I pinned the worker version to match my Unraid server's release:

```env
IMMICH_VERSION=release

```

And in `D:\immich-ml\docker-compose.yml`, I defined the CUDA-enabled container with GPU device reservations inlined:

```yaml
name: immich_remote_ml

services:
  immich-machine-learning:
    container_name: immich_machine_learning
    image: ghcr.io/immich-app/immich-machine-learning:${IMMICH_VERSION:-release}-cuda
    ports:
      - "3003:3003"
    volumes:
      - D:/immich-ml/cache:/cache
    restart: always
    deploy:
      resources:
        reservations:
          devices:
            - driver: nvidia
              count: 1
              capabilities: [gpu]

```

Bringing it up from a regular user PowerShell prompt pulled the image and started the service on port `3003`:

```powershell
cd D:\immich-ml
docker compose up -d

```

### Opening the Windows Firewall

By default, Windows Defender Firewall blocks inbound LAN traffic to WSL 2 / Docker Desktop ports. From an elevated PowerShell session, I added an inbound rule scoped to my Private network profile:

```powershell
New-NetFirewallRule -DisplayName "Immich Remote ML" -Direction Inbound -Protocol TCP -LocalPort 3003 -Action Allow -Profile Private

```

### Pointing Immich to the Remote Worker

In the Immich web interface under **Administration → Settings → Machine Learning Settings**, I added the Windows PC's LAN endpoint (`http://192.168.1.196:3003`) to the **URL** list and moved it to the top position above the local container fallback (`http://127.0.0.1:3003`).

Leaving the local URL second in the list provides automatic failover: Immich routes ML jobs to the RTX 3070 Ti whenever the Windows box is awake, and seamlessly falls back to CPU processing on Unraid if I ever reboot or shut down the gaming PC.

### Verifying CUDA Execution

To confirm ONNX Runtime inside the container was actually executing on the GPU rather than falling back to CPU, I ran a quick provider check:

```powershell
docker exec -it immich_machine_learning python -c "import onnxruntime as ort; print(ort.get_available_providers())"

```

Seeing `['TensorrtExecutionProvider', 'CUDAExecutionProvider', 'CPUExecutionProvider']` in the output confirmed hardware acceleration was active. Triggering a full **Smart Search** job under **Administration → Job Queues** immediately loaded `ViT-B-32__openai` into ~1.7 GB of VRAM and chewed through the photo library at a fraction of the time my Unraid CPU would have taken.


## Conclusion

The final result in Immich, hosted on my Unraid server, is actually quite good.  Quickly testing the Smart Search feature with terms such as "volleyball" immediately yielded a ton of photos of my sons playing, both indoor and on the beach:

<img src="/img/posts/immich_smart_search_vball.jpg" class="img-fluid" /> 

Overall, I'm quite pleased with self-hosting photos using Immich.  It's nice this is self-contained on my LAN and I'm not relying on Google Photos (or similar) to process private photos.
