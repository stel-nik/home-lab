# Home Lab — Private GPU & AI Infrastructure

> A personal multi-device infrastructure using a Windows PC (RTX 3090) as a private GPU server, accessible securely from anywhere via a Tailscale VPN mesh.

I built this because I wanted to run large language models locally, without API 
costs and data leaving my network. I also wanted to make a single powerful Windows 
PC accessible from my laptops and phones without exposing anything to the public 
internet. SSH gives me full remote development with the PC's GPU directly in VS Code, 
while a browser-based chat UI allows quick model access from any device including 
phones. Additionally, I am managing GPU memory carefully enough to switch between a 
coding assistant and a RAG pipeline without conflicts.

The result is a private mesh network where any of my devices can reach the pc-GPU server 
securely, use it for development, LLM inference or game streaming, and where I can wake the machine 
remotely from anywhere in the world. 

---

## Architecture Overview

![Network topology](docs/topology.png)

**Devices:**
- 🖥 **Windows PC** — RTX 3090, primary GPU server, runs Ollama + Docker
- 💻 **Linux Mint XFCE x2** — dev laptops, SSH into PC or use WebUI
- 📱 **Pixel 10 Pro + Huawei P30** — mobile access via Open WebUI

---

## Stack & Tools

| Category | Tool | Purpose |
|---|---|---|
| VPN Mesh | [Tailscale](https://tailscale.com) | Zero-config WireGuard VPN, connects all devices privately |
| SSH | [Termius](https://termius.com) / VS Code Remote SSH | Remote terminal and dev environment |
| LLM Serving | [Ollama](https://ollama.com) | Local model serving (Windows app or Docker) |
| LLM UI | [Open WebUI](https://github.com/open-webui/open-webui) | Browser-based chat UI on Linux/mobile |
| AI Coding | [Roo (VS Code extension)](https://github.com/RooVetGit/Roo-Code) | LLM-powered coding assistant in VS Code |
| Containers | [Docker](https://docker.com) | RAG/agent stack, Ollama, Qdrant, Open WebUI |
| RAG Project | [ClinicalRAG](https://github.com/stel-nik/clinical-rag) | On-prem RAG system built on this infrastructure |
| Streaming | [Sunshine](https://github.com/LizardByte/Sunshine) / [Moonlight](https://moonlight-stream.org) | Low-latency GPU game streaming to any device |
| Power | Wake-on-LAN | Remote machine power-on from anywhere over Tailscale |

---

## Why Tailscale?

Tailscale builds a private WireGuard mesh between all your devices, no port forwarding, public IP exposure or VPN server to manage. Every device gets a stable private IP (e.g. `100.x.x.x`) that works anywhere in the world.

This means:
- SSH from a Linux laptop to the Windows PC over Tailscale → same as being on the same LAN
- Open WebUI running on Linux is reachable from phones at `http://<linux-tailscale-ip>:3000`
- Ollama on Windows is reachable from any device at `http://<windows-tailscale-ip>:11434`
- Wake-on-LAN magic packets routed through Tailscale reach the PC even when it's sleeping

---

## Setup Guides

### 1. Tailscale Mesh

Install Tailscale on every device and log in with the same account:

```bash
# Linux
curl -fsSL https://tailscale.com/install.sh | sh
sudo tailscale up

# Windows / Android / iOS — download from tailscale.com
```

Find device IPs:
```bash
tailscale ip -4        # your own IP
tailscale status       # all devices in your mesh
```

---

### 2. Ollama on Windows — Expose to Network

By default Ollama only listens on localhost. To expose it to Tailscale:

1. Open **System Environment Variables** on Windows
2. Add: `OLLAMA_HOST = 0.0.0.0`
3. Restart Ollama

Test from Linux:
```bash
curl http://<windows-tailscale-ip>:11434/api/tags
```

---

### 3. Open WebUI on Linux (Docker)

Run once to create the container with persistent storage:

```bash
docker run -d -p 3000:8080 \
  -e OLLAMA_BASE_URL=http://<windows-tailscale-ip>:11434 \
  -v open-webui:/app/backend/data \
  --name open-webui \
  ghcr.io/open-webui/open-webui:main
```

After this, always use `start`/`stop` — never `docker run` again:

```bash
docker start open-webui   # start
docker stop open-webui    # stop, frees resources
docker ps -a              # find container name if forgotten
```

Access from any device on Tailscale:
```
http://<linux-tailscale-ip>:3000
```

---

### 4. VS Code Remote SSH + Roo

On Linux laptop, connect to Windows PC in VS Code:

1. Install **Remote - SSH** extension in VS Code
2. `Ctrl+Shift+P` → `Remote-SSH: Connect to Host`
3. Enter: `user@<windows-tailscale-ip>`
4. VS Code now runs on Windows — Roo uses the GPU directly via localhost

In Roo settings:
```
Base URL: http://localhost:11434
Model:    qwen3-coder:30b
```

This is better than pointing Roo at the remote IP, inference tokens stream locally with zero network latency.

---

### 5. Wake-on-LAN

**On Windows (one-time setup):**
1. Enable Wake-on-LAN in BIOS/UEFI
2. In Device Manager → Network Adapter → Power Management → enable "Allow this device to wake the computer"

**Send magic packet from Linux:**
```bash
sudo apt install wakeonlan
wakeonlan <windows-mac-address>

# or via Tailscale (works remotely):
wakeonlan -i <windows-tailscale-ip> <windows-mac-address>
```

Find Windows MAC address:
```powershell
getmac /v
```

---

### 6. Sunshine / Moonlight Game Streaming

- **Sunshine** runs on the Windows PC (server): install from [GitHub releases](https://github.com/LizardByte/Sunshine/releases)
- **Moonlight** runs on any client device (laptop, phone, TV): install from [moonlight-stream.org](https://moonlight-stream.org)

Sunshine uses NVIDIA NVENC for hardware-accelerated encoding on the RTX 3090, giving very low latency streaming (~5ms on LAN, ~20-40ms over Tailscale WAN).

Configure Sunshine at `https://localhost:47990` on Windows after install.

---

## Workflow Cheatsheet

### GPU Resource Management

The RTX 3090 (24GB VRAM) can't run everything at once. Rule: **one workload at a time**.

| Mode | What runs | VRAM used |
|---|---|---|
| Coding | qwen3-coder:30b (Windows Ollama) | ~23GB |
| RAG app | Docker stack (Ollama + Qdrant + API) | ~23GB |

### Switching Modes (Windows PowerShell as Admin)

**Kill Ollama:**
```powershell
taskkill /IM ollama.exe /F
```

**Kill Docker Desktop (when started headless via SSH):**
```powershell
taskkill /IM "Docker Desktop.exe" /F
taskkill /IM "com.docker.backend.exe" /F
taskkill /IM "dockerd.exe" /F
```

**Check what's using port 11434:**
```powershell
netstat -ano | findstr :11434
```

### Linux Docker Permission Fix

If you get `permission denied` on Docker after reboot:
```bash
# one-time fix:
sudo usermod -aG docker $USER
# then fully log out and log back in (not just new terminal)

# verify:
groups   # docker should appear in the list
```

---
## GPU & CUDA Setup

All GPU workloads depend on NVIDIA CUDA running on the host (Windows PC).

| Component | Requirement |
|---|---|
| Ollama (Windows) | CUDA via NVIDIA driver — no separate install needed |
| Docker GPU passthrough | NVIDIA Container Toolkit (`nvidia-container-toolkit`) |
| Sunshine streaming | NVENC via NVIDIA driver |

**Check CUDA is working:**
\```bash
# Windows
nvidia-smi

# Inside Docker container
docker exec ollama nvidia-smi
\```

**NVIDIA Container Toolkit (one-time setup on Windows/WSL2):**
\```bash
# allows Docker containers to access the GPU
nvidia-ctk runtime configure --runtime=docker
sudo systemctl restart docker
\```

---
## Design Decisions & Trade-offs

**- Why not just SSH from phone?**\
Termius works great for terminal SSH from phones, but Open WebUI gives a proper chat interface, better for quick questions without a keyboard.

**- Why Open WebUI on Linux, not Windows?**\
On Windows, `ollama run <model>` in the terminal is enough. Open WebUI adds value on devices that don't have Ollama installed and need a network endpoint.

**- Why SSH into Windows for coding instead of pointing Roo at the remote IP?**\
When Roo runs locally on Linux and sends inference to Windows over Tailscale, every completion token streams over the network. When you SSH into Windows and run Roo there, inference is `localhost` and there is no network hop for tokens which provides noticeably faster completions.

**- Why not run the coding model alongside the RAG stack?**\
qwen3-coder:30b uses ~23GB VRAM. The RAG stack (Ollama model + Qdrant) uses ~23GB. They don't fit together on a 24GB card. A smaller models would fit but the performance would decrease dramatically.

**- Why Tailscale over a self-hosted VPN?**\
Zero maintenance. WireGuard performance. NAT traversal via DERP relays when direct connection isn't possible. The free tier covers all personal devices.

---

## Related Project

This infrastructure hosts **[ClinicalRAG](https://github.com/stel-nik/clinical-rag)** — a private on-prem RAG system and LLM agent for clinical document Q&A built with FastAPI, Qdrant, Ollama, and MCP.

---

