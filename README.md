**# Home Lab: Private GPU Server for Local AI
 
A Windows PC with an RTX 3090 that I use as a private GPU server. It runs local LLMs and hosts my on-prem RAG project, [ClinicalRAG](https://github.com/stel-nik/clinical-rag). I can reach it from my laptops and phones over a Tailscale (WireGuard) VPN, with no ports open to the public internet. For full remote desktop I use Sunshine and Moonlight, and for lighter tasks SSH or a browser is enough.
 
I built it to run LLMs without API costs and without sending data outside my own network.
 
## Highlights
 
- **Local LLM serving** on a 24GB GPU with Ollama, used for coding, chat and RAG
- **Private remote access** from any of my devices through a VPN mesh, with no port forwarding
- **Remote wake-up** through an always-on Linux laptop, so the PC can sleep when I don't need it
- **Remote desktop** with Sunshine / Moonlight, using the GPU to encode the video
- **Remote GPU development** with VS Code over SSH
- **Used from abroad:** I have woken the PC and streamed its desktop from another country
 
## Architecture
 
```mermaid
flowchart LR
    subgraph remote["Anywhere, over Tailscale"]
        laptop["Linux dev laptop"]
        phone["Phones"]
    end
 
    subgraph home["Home network"]
        relay["Always-on Linux laptop<br/>wake-up relay"]
        pc["Windows PC, RTX 3090<br/>Ollama, Docker, ClinicalRAG"]
    end
 
    webui["Open WebUI<br/>Docker, on either Linux laptop"]
 
    laptop -->|"SSH, VS Code, Moonlight"| pc
    laptop -->|"SSH"| relay
    relay -.->|"Wake-on-LAN packet"| pc
    phone -->|"browser :3000"| webui
    webui -->|"Ollama API :11434"| pc
```
 
**How the wake-up works:** a sleeping PC isn't connected to the VPN, so I can't reach it directly. I SSH into the always-on laptop, and it sends the Wake-on-LAN packet over the local network. Once the PC is awake, I connect to it directly.
 
**Where Open WebUI runs:** on either Linux laptop. It only needs to reach Ollama on the PC over Tailscale.
 
## Stack
 
| Area | Tools |
|---|---|
| Networking | Tailscale (WireGuard), SSH, Wake-on-LAN |
| LLM serving | Ollama, Open WebUI |
| Containers | Docker, WSL2 with GPU access |
| Development | VS Code Remote SSH, Zoo Code / Kilo Code with a local model |
| Remote desktop | Sunshine / Moonlight, encoded on the GPU with NVENC |
| Hardware | RTX 3090 (24GB), 2 Linux Mint laptops, Android phones |
 
## Security
 
- Nothing is exposed to the public internet. All remote access goes through Tailscale.
- Ollama has no login, so any device on my home network can reach it. I accept that because I trust the devices on it, and nothing is open to the internet.
- Prompts and documents sent to the local models stay on my own devices.
 
## Design decisions
 
**Why Tailscale and not my own VPN server?**
There is no server to maintain and no port to open on the router. The trade-off is that I depend on Tailscale to coordinate the connections.
 
**Why a relay laptop for Wake-on-LAN?**
The packet has to be sent from inside the home network, and the laptop was already always on. It is a single point of failure: if it goes down, I can't wake the PC remotely. That is acceptable for a home lab.
 
**Why several ways to connect?**
They overlap. Moonlight gives me the whole desktop, so it can do everything the others do, including coding and ClinicalRAG. I still keep the lighter options, because each one fits a different situation:
 
| Access | Best for |
|---|---|
| Moonlight | Full desktop and GUI apps, on a good connection |
| SSH / VS Code | Coding and running ClinicalRAG, also on a slow connection |
| Open WebUI | A quick chat with a model from a phone |
 
**Why run the coding assistant on the PC over SSH?**
The code, the tools and the model are then on the same machine, and only the editor UI goes over the network.
 
**Why only one GPU workload at a time?**
The coding model and the RAG stack each use about 23GB of VRAM, so they don't fit together on a 24GB card. I switch between them instead of using smaller models with weaker results.
 
## Setup
 
Step-by-step instructions, tests and troubleshooting are in [docs/setup.md](docs/setup.md).
 
**
