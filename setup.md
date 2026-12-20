# Setup Guide
 
Replace everything in `<...>` with your own values.
 
## 1. Tailscale
 
Install it on every device and log in with the same account. On Windows and Android, use the installers from [tailscale.com](https://tailscale.com).
 
```bash
# Linux
curl -fsSL https://tailscale.com/install.sh | sh
sudo tailscale up
```
 
**Test:**
 
```bash
tailscale status                        # lists all your devices
tailscale ping <windows-tailscale-ip>   # shows if the connection is direct or via DERP
```
 
`via DERP` means the traffic goes through Tailscale's relay servers, which is usually slower than a direct connection.
 
## 2. Ollama on Windows
 
Ollama only listens on localhost by default. To reach it from other devices:
 
1. Open **System Environment Variables** and add `OLLAMA_HOST` = `0.0.0.0`
2. Restart Ollama
 
This makes Ollama listen on every network interface, and it has no login. Any device on the home network can use it, so only do this on a network you trust.
 
**Test from a Linux laptop:**
 
```bash
curl http://<windows-tailscale-ip>:11434/api/tags   # should list the models
```
 
**If it fails:** check that Ollama is running, that Tailscale is connected on both devices, and that Windows Firewall allows Ollama.
 
## 3. Open WebUI on Linux
 
Create the container once:
 
```bash
docker run -d -p 3000:8080 \
  -e OLLAMA_BASE_URL=http://<windows-tailscale-ip>:11434 \
  -v open-webui:/app/backend/data \
  --name open-webui \
  ghcr.io/open-webui/open-webui:main
```
 
After that, only start and stop it:
 
```bash
docker start open-webui
docker stop open-webui
```
 
**Test:** open `http://<linux-tailscale-ip>:3000` on a phone connected to Tailscale.
 
**If no models show up:** run the `curl` test from step 2 on this laptop. If it fails, the problem is Ollama or the firewall, not Open WebUI.
 
**If Docker says `permission denied`:**
 
```bash
sudo usermod -aG docker $USER   # then log out and back in
groups                          # docker should be in the list
```
 
## 4. VS Code over SSH with a local coding model
 
Enable the SSH server on Windows (PowerShell as Admin):
 
```powershell
Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0
Start-Service sshd
Set-Service -Name sshd -StartupType Automatic
```
 
On the Linux laptop:
 
1. Install the **Remote - SSH** extension in VS Code
2. `Ctrl+Shift+P` → `Remote-SSH: Connect to Host` → `user@<windows-tailscale-ip>`
3. Install [Zoo Code](https://github.com/Zoo-Code-Org/Zoo-Code) or [Kilo Code](https://github.com/Kilo-Org/kilocode) in the remote window
4. Choose **Ollama** as the provider, with `http://localhost:11434` and the model `qwen3-coder:30b`
 
`localhost` is the Windows PC here, because the extension runs there.
 
**Test:** send a short prompt and run `nvidia-smi` on the PC. VRAM use should go up.
 
## 5. Wake-on-LAN through the always-on laptop
 
On Windows, once:
 
1. Enable Wake-on-LAN in the BIOS/UEFI
2. Device Manager → Network Adapter → Power Management → "Allow this device to wake the computer"
3. Run `getmac /v` and note the MAC address of the Ethernet adapter
 
On the always-on laptop, once:
 
```bash
sudo apt install wakeonlan
```
 
Then wake the PC from any device on Tailscale:
 
```bash
ssh user@<relay-tailscale-ip> "wakeonlan <windows-mac-address>"
```
 
**Test:** put the PC to sleep, connect your other laptop to a phone hotspot and run the command. After about 30 seconds, `tailscale ping <windows-tailscale-ip>` should answer.
 
**If it doesn't wake:**
 
- Keep the PC awake, capture UDP port 9 in Wireshark and send the packet again. This shows if it arrives.
- If it arrives, check the BIOS and adapter settings, and that the MAC is for Ethernet, not Wi-Fi.
- If it wakes from sleep but not from shutdown, try turning off Windows Fast Startup.
 
## 6. GPU in Docker
 
Docker Desktop with the WSL2 backend can use the GPU through the NVIDIA driver installed on Windows.
 
**Test:**
 
```bash
nvidia-smi                                         # on Windows
docker run --rm --gpus all ubuntu nvidia-smi       # inside a container
```
 
If only the second one fails, run `wsl --update`, update the NVIDIA driver and restart Docker Desktop.
 
## 7. Sunshine and Moonlight
 
1. Install [Sunshine](https://github.com/LizardByte/Sunshine/releases) on the Windows PC
2. Open `https://localhost:47990` and set a login
3. Install [Moonlight](https://moonlight-stream.org) on the client and add the PC by its Tailscale IP
 
## Switching GPU workloads
 
| Mode | What runs | VRAM |
|---|---|---|
| Coding | `qwen3-coder:30b` in Ollama on Windows | ~23GB |
| RAG | ClinicalRAG Docker stack | ~23GB |
 
Stop one before starting the other (PowerShell as Admin):
 
```powershell
# stop Ollama on Windows
taskkill /IM "ollama app.exe" /F
taskkill /IM ollama.exe /F
 
# stop Docker Desktop when it was started over SSH
taskkill /IM "Docker Desktop.exe" /F
taskkill /IM "com.docker.backend.exe" /F
 
# check that the port and the GPU are free
netstat -ano | findstr :11434
nvidia-smi
```
 
