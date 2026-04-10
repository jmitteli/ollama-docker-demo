# Ollama Docker Demo — Local LLM with AMD GPU Acceleration

A walkthrough of setting up Ollama with Open WebUI in Docker containers on a Fedora Linux workstation with an AMD GPU using ROCm for hardware acceleration.

This was done as a cloud services course exercise at Oulu University of Applied Sciences (Oamk), Week 5.

---

## Platform Specifications

| Component | Details |
|-----------|---------|
| **CPU** | AMD Ryzen 9 9950X3D |
| **GPU** | AMD Radeon RX 7900 XTX (24 GB GDDR6) |
| **RAM** | 64 GB DDR5 |
| **OS** | Fedora Linux (Workstation) |
| **Docker** | v29.3.1 |
| **Docker Compose Plugin** | v5.1.1 |
| **Ollama Image** | ollama/ollama:rocm |
| **Open WebUI Image** | ghcr.io/open-webui/open-webui:main |

---

## Project Structure

```
ollama-docker-demo/
└── compose.yaml        # Docker Compose configuration
```

---

## compose.yaml

```yaml
services:
  ollama:
    image: ollama/ollama:rocm
    container_name: ollama
    restart: unless-stopped
    devices:
      - /dev/kfd                     # AMD compute device, required for ROCm
      - /dev/dri/renderD128          # RX 7900 XTX specifically, not the iGPU
    volumes:
      - ollama_data:/root/.ollama    # Persist downloaded models
    ports:
      - "11434:11434"
    shm_size: '16gb'                 # Shared memory for ROCm GPU<->CPU transfers
    environment:
      - OLLAMA_MAX_LOADED_MODELS=1   # Only keep one model in memory at a time
      - OLLAMA_NUM_PARALLEL=1        # Single request at a time, saves memory

  open-webui:
    image: ghcr.io/open-webui/open-webui:main
    container_name: open-webui
    restart: unless-stopped
    ports:
      - "3000:8080"                          # Access at http://localhost:3000
    environment:
      - OLLAMA_BASE_URL=http://ollama:11434  # Points to ollama container by name
    volumes:
      - open_webui_data:/app/backend/data    # Persist chats and settings
    depends_on:
      - ollama                               # Wait for ollama to start first

volumes:
  ollama_data:
  open_webui_data:
```

---

## Setup Walkthrough

### 1. Verify AMD GPU devices

Before starting, confirm the required device files exist:

```bash
ls /dev/kfd /dev/dri
```

Identify which render node belongs to your discrete GPU vs iGPU:

```bash
ls -la /dev/dri/by-path/
```

In this setup:
- `pci-0000:03:00.0` → `renderD128` = RX 7900 XTX (discrete GPU)
- `pci-0000:7b:00.0` → `renderD129` = Ryzen iGPU

Use `renderD128` in the compose file.

### 2. Install Docker and the Compose plugin

```bash
sudo dnf install docker-ce docker-ce-cli containerd.io

# Start and enable Docker
sudo systemctl enable --now docker

# Add your user to the docker group to avoid needing sudo every time
sudo usermod -aG docker $USER

# Apply group change to current shell without logging out
newgrp docker
```

Install the Docker Compose plugin:

```bash
sudo dnf install docker-compose-plugin

# Verify
docker compose version
```

### 3. Start the containers

```bash
# Validate compose.yaml syntax
sudo docker compose config

# Start in detached mode (background)
sudo docker compose up -d

# Watch logs to confirm ROCm GPU detection
sudo docker compose logs -f ollama
```

Confirm GPU is detected in the logs — look for:

```
library=ROCm compute=gfx1100 name=ROCm0 description="AMD Radeon RX 7900 XTX"
```

### 4. Pull a model

```bash
# Pull Llama 3.1 8B (~4.7 GB) — fits fully in 24 GB VRAM
sudo docker exec ollama ollama pull llama3.1:8b

# Or pull the recommended coding model (~9 GB)
sudo docker exec ollama ollama pull qwen2.5-coder:14b
```

### 5. Open the Web UI

Navigate to `http://localhost:3000` in your browser. Create a local admin account on first launch, then select your model from the dropdown.

---

## Docker Commands Reference

| Command | Purpose |
|---------|---------|
| `sudo docker compose up -d` | Start all containers in background |
| `sudo docker compose down` | Stop and remove containers |
| `sudo docker compose logs -f` | Follow logs for all containers |
| `sudo docker compose logs -f ollama` | Follow Ollama logs only |
| `sudo docker compose config` | Validate compose.yaml syntax |
| `sudo docker exec ollama ollama list` | List downloaded models |
| `sudo docker exec ollama ollama pull <model>` | Download a model |
| `sudo docker exec ollama ollama rm <model>` | Remove a model |
| `sudo docker exec ollama ollama ps` | Show currently loaded models |
| `sudo docker exec ollama ollama stop <model>` | Unload a model from memory |
| `sudo docker exec -it ollama ollama run <model>` | Chat via terminal |
| `sudo docker stats --no-stream` | Show container memory usage |
| `sudo docker system df` | Show disk usage by Docker volumes |

---

## Models Tested

| Model | Size on Disk | VRAM Required | Result |
|-------|-------------|---------------|--------|
| `llama3.1:8b` | ~5 GB | ~5 GB | ✅ Fully GPU accelerated, fast |
| `llama3.1:70b` | ~40 GB | ~35 GB Q4 | ❌ Too large — 47 GB spills to RAM, CPU bottleneck |
| `qwen2.5-coder:32b` | ~20 GB | ~22 GB Q4 | ⚠️ Right at VRAM limit, KV cache causes spillover |
| `qwen2.5-coder:14b` | ~9 GB | ~9 GB | ✅ Sweet spot — fully GPU accelerated |

### Recommended models for 24 GB VRAM

```bash
ollama pull llama3.1:8b           # General chat, very fast
ollama pull qwen2.5-coder:14b     # Coding assistant, sweet spot
ollama pull gemma3:12b            # Good general purpose alternative
```

---

## Architecture

```
Browser (localhost:3000)
        │
        ▼
┌─────────────────────────────────────────┐
│         Docker Compose Network          │
│                                         │
│  ┌─────────────┐      ┌─────────────┐  │
│  │  Open WebUI │─────▶│   Ollama    │  │
│  │  port 8080  │ API  │  port 11434 │  │
│  └─────────────┘      └──────┬──────┘  │
│         │                    │         │
│  open_webui_data        ollama_data    │
│  (Docker volume)        (Docker volume)│
└─────────────────────────────────────────┘
                               │
                               ▼
                    AMD RX 7900 XTX
                    ROCm / /dev/kfd
```

Each service runs in its own isolated container. They communicate over Docker's internal network using the service name as hostname — `http://ollama:11434` resolves automatically inside the network.

---

## Understanding Memory and GPU Usage

### Why model size relative to VRAM matters

When a model fits entirely in VRAM, the GPU feeds itself at ~960 GB/s internally. When it spills into system RAM, data must travel over the PCIe bus (~64 GB/s) which is ~10x slower. This is why GPU utilization drops to near 0% even though the GPU has work to do — it spends most of its time waiting for data from RAM.

```
Model fits in VRAM:   RAM → VRAM once at load → GPU runs at full speed
Model too large:      RAM → PCIe → GPU → stall → RAM → PCIe → GPU → stall...
```

Monitor GPU wattage as a quick indicator:
- **~60W** = GPU idle, CPU doing the work (bad)
- **150-250W** = GPU fully loaded (good)

### Linux memory reporting

`free -h` can be misleading when running large models:

```
Mem:  total=60G  used=15G  free=1G  cached=44G  available=45G
```

The model is stored in the `cached` column via `mmap()` — Linux maps the model file directly into memory. It shows as "cached" not "used" because technically the OS could evict those pages, but in practice it won't while Ollama is running. Use `btop` or `ps aux` for per-process physical RAM (`RES` column) for a more accurate picture.

### KV cache and context length

The KV cache stores the conversation context in VRAM/RAM and grows linearly with context length. Default context of 32768 tokens can use 6-7 GB on its own for large models. If you're hitting memory errors, reduce context length in Open WebUI:

`Settings → Models → Context Length → 2048`

---

## Common Problems and Fixes

### `unknown shorthand flag: 'd' in -d`

Docker is installed but the Compose plugin is missing. The old standalone `docker-compose` command has been replaced by the plugin.

```bash
sudo dnf remove docker-buildx        # Remove conflicting old package
sudo dnf install docker-compose-plugin
docker compose version               # Verify
```

### `volumes must be a mapping` or `missing a mount target`

YAML syntax error in `compose.yaml`. The most common cause is a space in the volume definition:

```yaml
# Wrong — space after colon
- ollama_data: /root/.ollama

# Correct — no space
- ollama_data:/root/.ollama
```

Also check that the top-level `volumes:` block has 2-space indentation:

```yaml
volumes:
  ollama_data:        # 2 spaces — correct
  open_webui_data:
```

### `permission denied while trying to connect to the Docker API`

Your user is not yet in the `docker` group. Either use `sudo` or apply the group to the current session:

```bash
newgrp docker
```

A full logout/login is needed for the group change to persist permanently.

### GPU not detected — Ollama falls back to CPU

Check that ROCm detection appears in the logs:

```bash
sudo docker compose logs ollama | grep -i "rocm\|gpu\|hip\|gfx"
```

If missing, the container may not have the correct device permissions. Add `group_add` to the compose file:

```yaml
ollama:
  ...
  group_add:
    - video     # Access to /dev/dri devices
    - render    # Access to /dev/kfd
```

Then restart:

```bash
sudo docker compose down
sudo docker compose up -d
```

### `model requires more system memory than is available`

The model is too large for available RAM after VRAM is accounted for. Solutions:

1. Stop any currently loaded model first: `sudo docker exec ollama ollama stop <model>`
2. Close memory-heavy applications (browser, Discord, etc.)
3. Reduce context length in Open WebUI settings
4. Use a smaller model — for 24 GB VRAM, stay under ~14B parameters for best results
5. Make sure `shm_size: '16gb'` is set in compose.yaml (Docker default is only 64 MB)

### Model runs but GPU wattage stays low (~60W)

The model is spilling into RAM and the CPU has become the bottleneck. The GPU finishes its layers almost instantly then sits idle waiting for the CPU to process the RAM-resident layers. Use a smaller model that fits entirely in VRAM.

---

## Verifying GPU Acceleration

```bash
# Check what processor is being used
sudo docker exec ollama ollama ps
# Look for 100% GPU in the PROCESSOR column — not CPU/GPU split

# Watch GPU utilization on the host
watch -n 1 rocm-smi

# Or check raw GPU busy percentage
watch -n 1 cat /sys/class/drm/card1/device/gpu_busy_percent
```

When fully GPU accelerated you should see:
- `PROCESSOR: 100% GPU` in `ollama ps`
- GPU wattage 150-250W in btop
- VRAM usage matching the model size
- Generation speed 30-60 tokens/second for 8-14B models

---

## Removing Models

```bash
# List downloaded models and their sizes
sudo docker exec ollama ollama list

# Remove a specific model
sudo docker exec ollama ollama rm llama3.1:70b

# Check how much space was freed
sudo docker system df
```

---

## References

- [Ollama Docker Hub](https://hub.docker.com/r/ollama/ollama)
- [Ollama Docker documentation](https://docs.ollama.com/docker)
- [Open WebUI GitHub](https://github.com/open-webui/open-webui)
- [ROCm documentation](https://rocm.docs.amd.com)