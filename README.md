# homelab

Self-administered cloud server (Hetzner Cloud VPS, own domain) that I set up and have maintained on my own since February 2026. It hosts my blog and a small set of services for a tabletop role-playing (TRPG) community.

## Stack

| Layer | Choice |
|---|---|
| Host | Hetzner Cloud CX23 — 2 vCPU, 4 GB RAM, 40 GB SSD (Nuremberg, eu-central) |
| OS | Ubuntu 24.04 LTS |
| Containers | Docker, managed through the [1Panel](https://github.com/1Panel-dev/1Panel) web panel |
| Reverse proxy / TLS | [Nginx Proxy Manager](https://github.com/NginxProxyManager/nginx-proxy-manager) |
| Remote access | SSH |

## Services

| Container | Image | Role |
|---|---|---|
| `nginx-proxy-manager` | `jc21/nginx-proxy-manager` | Reverse proxy: routes the domain to the blog and handles HTTPS |
| `hexo-blog` | custom image (Hexo 7 + Butterfly theme, served by Nginx) | Personal blog |
| `sealdice` | `ghcr.io/sealdice/sealdice` | Chatbot based on the open-source [SealDice](https://github.com/sealdice/sealdice-core) framework (TRPG dice bot), which I deployed and configured and connected to the Qwen LLM API |
| `foundryvtt` | `felddy/foundryvtt` | [Foundry VTT](https://foundryvtt.com/) virtual tabletop server for online TRPG sessions |

```mermaid
flowchart LR
    U[Users / Internet] -->|80 / 443| NPM[Nginx Proxy Manager<br/>TLS termination]
    NPM --> BLOG[hexo-blog]
    U --> FVTT[foundryvtt]
    BOT[sealdice] -->|HTTPS| QWEN[Qwen LLM API]
    BOT <--> CHAT[Chat platform]
    ADMIN[Me] -->|SSH| HOST[(Ubuntu 24.04 host<br/>Docker + 1Panel)]
```

## What I learned

- Running several containerised services on a small VPS and keeping them up for months
- Putting a service behind a reverse proxy with HTTPS on my own domain
- Connecting an existing open-source framework to an LLM API through configuration, without publishing the API key
- Thinking about the attack surface of a public-facing server (exposed ports, admin interfaces, SSH)

## Hardening roadmap

- [ ] Cloud firewall in front of the host: only 22 / 80 / 443 open to the Internet (Docker-published ports bypass `ufw`, so filtering is done at the Hetzner level)
- [ ] Admin interfaces (1Panel, proxy manager) reachable only through an SSH tunnel
- [ ] SSH: key-only authentication, no password login, non-root user with `sudo`
- [ ] All web services routed through the reverse proxy only (no direct container ports)
- [ ] Pinned image versions instead of `latest` / `edge` tags, scheduled updates
- [ ] Automatic security updates (`unattended-upgrades`) and periodic reboots for kernel patches
- [ ] Backups / snapshots of service data and configuration

## Security note

No credentials are stored in this repository. API keys, tokens and passwords live in local `.env` files or in the panel, and are excluded by `.gitignore`.
