# LanWard — Air-Gapped LAN DNS & Windows Endpoint Security Monitor

> **100% Self-Hosted · Zero Cloud Upload · 5-Min Agentless Router DNS Setup · Slack / Teams / JANDI / Telegram Alerts**

🌐 **Live Console Preview, ROI Calculator & Website:** https://lanward.pages.dev  
⬇️ **Direct Windows x64 Download (v1.1.0 Community — Free for 5 PCs):** [LanWard-Community-v1.1.0-win-x64.zip](https://github.com/RedSugarMilkTea108303/lanward-releases/releases/download/v1.1.0/LanWard-Community-v1.1.0-win-x64.zip)  
🔐 **SHA-256 Verification:** Included in [Release v1.1.0](https://github.com/RedSugarMilkTea108303/lanward-releases/releases/tag/v1.1.0) (`LanWard-SHA256SUMS.txt`)

---

## Why LanWard?

Small and mid-sized teams (10–150 Windows PCs) often need practical visibility into **external cloud uploads (Google Drive, Dropbox, WeTransfer, MYBOX), GenAI tools (ChatGPT, Claude), USB drive insertions, and after-hours activity** — without paying $10–$25/PC/month to cloud DLP vendors or shipping internal office logs to third-party servers.

- **Agentless 5-Minute Start (Router DNS Mode)**: Set LanWard as your office router's primary DHCP DNS (with `8.8.8.8` as secondary) to log watchlist domain access and detect unknown rogue LAN IPs across every Windows, macOS, Linux, and mobile device with zero installs.
- **100% Air-Gapped & Self-Hosted**: Single `.NET 10` executable writing local daily JSONL logs — no Docker, no external database, zero outbound telemetry.
- **Optional Lightweight Windows Tray Agent**: Tracks USB drive insertions (`WM_DEVICECHANGE`), active app usage, and idle/after-hours activity, with zero-touch **AD GPO & WinRM batch deployment** scripts included.
- **Privacy-First & Transparent**: Strictly **no keylogging** and **no stealth screenshots**. Automatically masks sensitive window titles (`Password`, `KeePass`, `Bitwarden`, `Payroll`, `Bank`) and includes an employee security notice template.
- **Real-Time Alerts & Daily Digest**: Push alerts to **Slack, Microsoft Teams, Discord, JANDI, or Telegram** plus scheduled 09:00 daily digests.

---

## Transparent Indie Flat-Rate Licensing (No Per-Seat SaaS Tax)

| Plan | PC Agents | LAN DNS Auditing | Log Retention | Pricing |
|---|---|---|---|---|
| **Community (Free)** | Up to 5 PCs | 5 IPs analyzed *(DNS relay 100% unlimited)* | 7 days | **$0 / Forever** |
| **Starter** | Up to 15 PCs | Unlimited LAN IPs | 30 days + CSV export | **$39/yr (₩49,000/yr)** |
| **Pro** | Up to 30 PCs | Unlimited LAN IPs | 90 days + CSV + GPO + Alerts | **$89/yr (₩99,000/yr)** |
| **Business** | Up to 150 PCs | Unlimited LAN IPs | 365 days + All Pro features | **$199/yr (₩249,000/yr)** |

> All paid licenses use **100% offline ECDSA P-256 keys (`LW1.`)** delivered immediately on-screen after checkout — works even inside completely air-gapped networks.

👉 **Explore the interactive preview & ROI calculator:** https://lanward.pages.dev

---

## Quick Start (5 Minutes)

1. Download and extract [`LanWard-Community-v1.1.0-win-x64.zip`](https://github.com/RedSugarMilkTea108303/lanward-releases/releases/download/v1.1.0/LanWard-Community-v1.1.0-win-x64.zip) on an always-on internal Windows PC/Server.
2. Run `LanWard.Server.exe` and open `http://localhost:5080`.
3. *(Optional Agentless Mode)* Point your router's DHCP Primary DNS to the server's LAN IP (and Secondary DNS to `8.8.8.8`).

*(Note: This repository hosts official compiled release binaries and SHA-256 checksums only.)*

📧 **Support / Remote Setup Inquiries:** `108303love@gmail.com`
