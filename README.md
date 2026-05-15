# Homelab AI Setup — Ollama + Tailscale

A fully private, self-hosted AI assistant accessible from any device using Ollama, Tailscale VPN, and local LLMs. No cloud. No subscriptions. No data leaving your network.

---

## Overview

This project documents how I set up a local AI environment on an Ubuntu laptop and made it securely accessible from my MacBook and iPhone from anywhere in the world using Tailscale VPN.

**Stack:**
- **Ollama** — local LLM runtime
- **Tailscale** — secure private VPN mesh network
- **Continue.dev** — AI coding assistant inside VS Code
- **Hollama** — native chat interface for Mac and iPhone

---

## Choosing a Model

Before pulling a model, consider your hardware. Larger models need more RAM and a stronger GPU/CPU.

| RAM | Recommended Model Size |
|-----|----------------------|
| 8GB or less | 7b or smaller |
| 16GB | 13b or 14b |
| 32GB+ | 30b+ |

This setup uses `qwen2.5-coder:7b` as an example — a coding-focused model that runs well on mid-range hardware. You can swap it out for any model that fits your setup:

```bash
ollama pull qwen2.5-coder:7b   # coding focused (used in this guide)
ollama pull llama3.1:8b        # good general purpose model
ollama pull mistral:7b         # fast and lightweight
```

Browse all available models at [ollama.com/library](https://ollama.com/library).

> Start with a 7b model and scale up based on your hardware performance.

---

## Hardware

| Device | Role |
|--------|------|
| Ubuntu Laptop | AI server — runs Ollama and hosts the model |
| MacBook | Client — accesses Ollama remotely via Tailscale |
| iPhone | Client — accesses Ollama remotely via Tailscale |

---

## Step 1 — Install Ollama on Ubuntu

```bash
curl -fsSL https://ollama.com/install.sh | sh
```

Pull the model:

```bash
ollama pull qwen2.5-coder:7b
```

Verify it's running:

```bash
ollama list
```

---

## Step 2 — Configure Ollama for Remote Access

By default Ollama only listens on localhost. We need it to accept connections from other devices.

Create a systemd override file:

```bash
sudo mkdir -p /etc/systemd/system/ollama.service.d
sudo nano /etc/systemd/system/ollama.service.d/override.conf
```

Add the following (spelling matters — "Environment" not "Enviroment"):

```ini
[Service]
Environment="OLLAMA_HOST=0.0.0.0"
```

Reload and restart:

```bash
sudo systemctl daemon-reload
sudo systemctl restart ollama
```

Verify Ollama is now listening on all interfaces:

```bash
ss -tlnp | grep 11434
```

You should see `0.0.0.0:11434` instead of `127.0.0.1:11434`.

---

## Step 3 — Allow Port Through Firewall (if UFW is active)

```bash
sudo ufw allow 11434/tcp
sudo ufw reload
sudo ufw status
```

---

## Step 4 — Install and Configure Tailscale

### On Ubuntu:

```bash
curl -fsSL https://tailscale.com/install.sh | sh
sudo tailscale up
```

Enable Tailscale to start automatically on boot:

```bash
sudo systemctl enable tailscaled
```

### On Mac:

```bash
brew install tailscale
sudo brew services start tailscale
sudo tailscale up
```

### On iPhone:
- Download **Tailscale** from the App Store
- Sign in with the same account

> Important: All devices must use the **same Tailscale account** to be on the same private network.

---

## Step 5 — Get Your Ubuntu Tailscale IP

```bash
tailscale ip
```

You'll get an IP like `100.x.x.x` — this is your private Tailscale address.

Verify all devices are connected:

```bash
tailscale status
```

---

## Step 6 — Test the Connection

From your Mac:

```bash
curl http://100.x.x.x:11434/api/tags
```

You should get a JSON response listing your installed models.

---

## Step 7 — Connect Continue.dev in VS Code

Install the **Continue** extension in VS Code, then configure `~/.continue/config.yaml`:

```yaml
name: Local Config
version: 1.0.0
schema: v1
models:
  - name: Qwen2.5-Coder 7b
    provider: ollama
    model: qwen2.5-coder:7b
    apiBase: http://100.x.x.x:11434
    roles:
      - chat
      - edit
      - apply
      - autocomplete
```

Replace `100.x.x.x` with your Ubuntu Tailscale IP. Save the file — Continue picks it up automatically.

---

## Step 8 — Connect Hollama (Mac and iPhone)

**Mac:**
- Download Hollama from [github.com/fmaclen/hollama](https://github.com/fmaclen/hollama/releases)
- Open Settings and add a server connection
- Set Base URL to `http://100.x.x.x:11434`
- Click Re-verify

**iPhone:**
- Download **Hollama** from the App Store
- Add server connection with the same Base URL

---

## How It Works

```
iPhone / MacBook
      |
   Tailscale VPN (encrypted tunnel)
      |
Ubuntu Laptop
      |
   Ollama
      |
Qwen2.5-Coder 7b (runs locally)
```

Every message you send from your Mac or iPhone travels through an encrypted Tailscale tunnel to your Ubuntu laptop. Ollama processes it locally using the Qwen model and sends the response back. Nothing leaves your private network.

---

## Use Cases

- Private AI coding assistant with no usage limits
- Autocomplete suggestions inside VS Code
- Chat interface accessible from any device
- Cybersecurity lab work without sending sensitive data to external APIs

---

## Notes

- Tailscale must be running on all devices for remote access to work
- Ubuntu laptop must be on and awake for connections to work
- The `OLLAMA_HOST=0.0.0.0` override is required — without it Ollama only accepts local connections
- Spelling in the override.conf file matters — `Environment` not `Enviroment`

---

## Author

Big Ty — U.S. Marine Corps Veteran | Cybersecurity Student | Homelab Enthusiast
