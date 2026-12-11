# homelab

Self-administered cloud server (Hetzner Cloud VPS, own domain) that I set up and have maintained on my own since February 2026. It hosts my blog and a small set of services for a tabletop role-playing (TRPG) community.

## Stack

| Layer | Choice |
|---|---|
| Host | Hetzner Cloud CX23 — 2 vCPU, 4 GB RAM, 40 GB SSD (Nuremberg, eu-central) |
| OS | Ubuntu 24.04 LTS |
| Containers | Docker, managed through the [1Panel](https://github.com/1Panel-dev/1Panel) web panel |
| Reverse proxy / TLS | [Nginx Proxy Manager](https://github.com/NginxProxyManager/nginx-proxy-manager) |
| Network filtering | Hetzner Cloud Firewall |
| Remote access | SSH (key-only) |

## Services

| Container | Image | Role |
|---|---|---|
| `nginx-proxy-manager` | `jc21/nginx-proxy-manager` | Reverse proxy: routes the domain and subdomains (blog, Foundry VTT) to the containers and handles HTTPS |
| `hexo-blog` | custom image (Hexo 7 + Butterfly theme, served by Nginx) | Personal blog |
| `sealdice` | `ghcr.io/sealdice/sealdice` | Chatbot based on the open-source [SealDice](https://github.com/sealdice/sealdice-core) framework (TRPG dice bot), which I deployed and configured and connected to the Qwen LLM API |
| `foundryvtt` | `felddy/foundryvtt` | [Foundry VTT](https://foundryvtt.com/) virtual tabletop server for online TRPG sessions |

```mermaid
flowchart LR
    U[Users / Internet] -->|80 / 443| FW{{Hetzner Cloud Firewall<br/>allow 22, 80, 443}}
    FW --> NPM[Nginx Proxy Manager<br/>TLS termination]
    NPM --> BLOG[hexo-blog]
    NPM -->|WebSocket| FVTT[foundryvtt]
    BOT[sealdice] -->|HTTPS| QWEN[Qwen LLM API]
    BOT <--> CHAT[Chat platform]
    ADMIN[Me] -->|SSH + tunnels to admin UIs| HOST[(Ubuntu 24.04 host<br/>Docker + 1Panel)]
```

## What I learned

- Running several containerised services on a small VPS and keeping them up for months
- Putting services behind a reverse proxy with HTTPS on my own domain and subdomains
- Connecting an existing open-source framework to an LLM API through configuration, without publishing the API key
- Auditing the attack surface of a public-facing server (listening ports, exposed admin interfaces) and reducing it with a cloud firewall and SSH tunnels

## Hardening roadmap

- [x] Cloud firewall in front of the host: only 22 / 80 / 443 open to the Internet (Docker-published ports bypass `ufw`, so filtering is done at the Hetzner level) — verified from outside with `Test-NetConnection`
- [x] Admin interfaces (1Panel, proxy manager) no longer exposed; reached through an SSH tunnel
- [x] Web services reachable from the Internet only through the reverse proxy (direct container ports blocked by the firewall)
- [x] SSH: key-only authentication (Ed25519); password and keyboard-interactive login disabled, root restricted to keys (`PermitRootLogin prohibit-password`) via a drop-in that overrides the cloud-init default — verified that forced password login is rejected
- [ ] SSH: day-to-day login as a non-root user with `sudo`
- [ ] Pinned image versions instead of `latest` / `edge` tags, scheduled updates
- [x] Containers set to `restart: unless-stopped` so every service comes back after a reboot (found during maintenance: only the proxy restarted on its own)
- [x] System brought up to date (`apt upgrade`, ~80 pending packages) and rebooted onto the patched kernel, after a snapshot
- [ ] Automatic security updates (`unattended-upgrades`) and periodic reboots for kernel patches
- [x] Pre-maintenance snapshot: clean shutdown, then a Hetzner snapshot of the whole server, then service health check after restart (`docker ps`)
- [ ] Scheduled automatic backups of service data and configuration

## Security note

No credentials are stored in this repository. API keys, tokens and passwords live in local `.env` files or in the panel, and are excluded by `.gitignore`.
