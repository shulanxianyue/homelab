# homelab

Self-administered Linux server (rented VPS with my own domain) that I have been running and maintaining on my own since June 2026.

> 🚧 Documentation in progress.

## What runs on it

- **Chatbot** — a conversational bot based on the open-source [SealDice](https://github.com/sealdice/sealdice-core) framework, which I deployed and configured, connected to the Qwen LLM API.
- **Other containerised services** under Docker.

## Planned contents

- [ ] Architecture overview (services, reverse proxy, domain / TLS)
- [ ] `docker-compose` files (secrets removed, see `.env.example`)
- [ ] Bot deployment and configuration notes
- [ ] Server hardening checklist (SSH, firewall, updates, backups)

## Security note

No credentials are stored in this repository. API keys, tokens and passwords live in local `.env` files, which are excluded by `.gitignore`.
