# Nemoclaw Setup Guide
Complete step-by-step guide for deploying Nemoclaw (NemoTron model) on a VPS with public HTTPS access via Caddy.

---

## Prerequisites
- A Linux VPS (Ubuntu/Debian) — root access required
- A domain or hostname pointing to the VPS (e.g. srv1468639.hstgr.cloud)
- An NVIDIA API key (free tier available at build.nvidia.com)
- A Telegram account (used during sandbox setup)

---

## Step 1 — Provision the VPS

Spin up a VPS with at least:
- 4 vCPUs, 8 GB RAM (16 GB recommended)
- Ubuntu 22.04 or Debian 12
- SSH access as root

Log in:
    ssh root@<your-vps-ip>

Update the system before proceeding:
    apt update && apt upgrade -y

---

## Step 2 — Get a Free NVIDIA API Key

### 2a — Install Docker Desktop (Windows)

If you are running this setup from a Windows machine, install Docker Desktop first:
    https://docs.docker.com/desktop/setup/install/windows-install/

Follow the installer prompts, then restart your machine before continuing.

### 2b — Get your NVIDIA API Key

1. Go to https://build.nvidia.com
2. Sign in or create a free account
3. Navigate to API Keys → Generate Key
4. Copy and save the key — you will need it in Step 3

---

## Step 3 — Install Nemoclaw

Run the one-line installer as root:

    curl -fsSL https://www.nvidia.com/nemoclaw.sh | bash

Follow the interactive prompts:
    1. "Do you agree to the terms?" → type: yes
    2. Memory optimisation question → type: Y
    3. Select provider → enter: 1
    4. Enter your NVIDIA API key when prompted
    5. Select model → enter: 1
       (Nemotron 3 Super 120B — nvidia/nemotron-3-super-120b-a12b)
    6. Enter sandbox name → type: aiwithhassan-nemoclaw
    7. Enter your Telegram username when prompted

Installation takes a few minutes. Wait for the prompt to return before continuing.

---

## Step 4 — Fix Shell Environment (PATH / NVM)

Run the following from root to ensure NVM and local binaries are always available:

    echo 'export NVM_DIR="$HOME/.nvm"' >> ~/.bashrc && \
    echo '[ -s "$NVM_DIR/nvm.sh" ] && \. "$NVM_DIR/nvm.sh"' >> ~/.bashrc && \
    echo 'export PATH="$PATH:$HOME/.local/bin"' >> ~/.bashrc && \
    source ~/.bashrc

Verify nemoclaw is on the PATH:
    nemoclaw --version

---

## Step 5 — Retrieve the Gateway Auth Token

1. Connect to the sandbox:
       nemoclaw aiwithhassan-nemoclaw connect

2. Inside the sandbox, run:
       python3 -c "import json; d=json.load(open('/sandbox/.openclaw/openclaw.json')); print('TOKEN:', d['gateway']['auth']['token'])"

3. Copy the token that is printed — save it somewhere safe.
   Example token (yours will differ):
       52c27e21805f8b4d9268a4f36274b9f2883aaea75155c41fc3648cd6364e504e

4. Exit the sandbox:
       exit

---

## Step 6 — Install and Configure Caddy (Reverse Proxy)

Caddy handles HTTPS termination and forwards traffic to the local OpenShell tunnel port.

### 6a — Install Caddy

    curl -1sLf 'https://dl.cloudsmith.io/public/caddy/stable/gpg.key' | gpg --dearmor -o /usr/share/keyrings/caddy-stable-archive-keyring.gpg
    curl -1sLf 'https://dl.cloudsmith.io/public/caddy/stable/debian.deb.txt' | tee /etc/apt/sources.list.d/caddy-stable.list
    apt update && apt install caddy -y

### 6b — Write the Caddyfile

Replace the hostname with your own domain or VPS hostname:

    cat > /etc/caddy/Caddyfile << 'EOF'
    srv1468639.hstgr.cloud {
        reverse_proxy 127.0.0.1:18789
    }
    EOF

### 6c — Start and enable Caddy

    systemctl restart caddy && systemctl enable caddy

Caddy will automatically obtain a TLS certificate via Let's Encrypt. Check status:
    systemctl status caddy

---

## Step 7 — Start the OpenShell Tunnel

This forwards the sandbox's local gateway port to the VPS (Run this if you get an error after step 6b, otherwise skip it):

    openshell forward start 18789 aiwithhassan-nemoclaw --background

Confirm the tunnel is running:
    openshell forward list
    ss -tlnp | grep 18789

You should see port 18789 listening. If not, see the Troubleshooting section below.

---

## Step 8 — Allow External Traffic in the OpenShell Config

By default the openclaw gateway only allows requests from localhost. Add your public domain to the allowed origins.

### 8a — Find the openclaw.json config inside the Docker volume

    find / -name "openclaw.json" 2>/dev/null | grep pvc

Note the full path returned (it will look similar to):
    /var/lib/docker/volumes/openshell-cluster-nemoclaw/_data/storage/pvc-<uuid>_openshell_workspace-aiwithhassan-nemoclaw/.openclaw/openclaw.json

### 8b — Add your domain to allowedOrigins

Replace the path below with the one found in 8a if it differs:

    python3 -c "
    import json
    path = '/var/lib/docker/volumes/openshell-cluster-nemoclaw/_data/storage/pvc-f6c2ee3f-e2c9-42b1-917b-2223244223c1_openshell_workspace-aiwithhassan-nemoclaw/.openclaw/openclaw.json'
    d = json.load(open(path))
    origins = d['gateway']['controlUi']['allowedOrigins']
    if 'https://srv1468639.hstgr.cloud' not in origins:
        origins.append('https://srv1468639.hstgr.cloud')
    json.dump(d, open(path, 'w'), indent=2)
    print('Done')
    "

---

## Step 9 — Restart the Gateway Inside the Sandbox

After editing the config, the gateway must be restarted to pick up the changes.

1. Connect to the sandbox:
       nemoclaw aiwithhassan-nemoclaw connect

2. Kill any existing gateway process and restart it:
       kill $(pgrep -f "openclaw gateway") 2>/dev/null; sleep 1 && openclaw gateway

   The gateway runs in the foreground. Use a tmux or screen session, or open a
   second SSH session to the VPS for further commands.

3. Exit the sandbox (or detach) once the gateway is confirmed running:
       exit

---

## Step 10 — Verify Everything is Working

From your local machine, open a browser and navigate to:
    https://srv1468639.hstgr.cloud

You should see the Nemoclaw / OpenClaw UI. Use the token from Step 5 to authenticate.

To test the API endpoint directly:
    curl -s https://srv1468639.hstgr.cloud/v1/models \
      -H "Authorization: Bearer <your-token>"

---

## Troubleshooting

**Port 18789 not listening**
- Run `openshell forward list` to check tunnel status
- Restart the tunnel: `openshell forward start 18789 aiwithhassan-nemoclaw --background`

**Gateway not responding inside sandbox**
- Connect: `nemoclaw aiwithhassan-nemoclaw connect`
- Kill and restart: `kill $(pgrep -f "openclaw gateway") 2>/dev/null; sleep 1 && openclaw gateway`

**Caddy returning 502 Bad Gateway**
- Confirm the tunnel is running: `ss -tlnp | grep 18789`
- Check Caddy logs: `journalctl -u caddy -n 50`

**TLS certificate not issued**
- Ensure ports 80 and 443 are open in the VPS firewall
- Ensure your domain DNS A record points to the VPS IP
- Open firewall ports: `ufw allow 80 && ufw allow 443`
ENDOFFILE