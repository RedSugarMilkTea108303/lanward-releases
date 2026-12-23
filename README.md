# LanWard Releases

Binary distribution repository for LanWard, a self-hosted Windows LAN DNS and endpoint (USB / active process) monitoring server.

- Website & documentation: https://lanward.pages.dev
- Latest release (`v1.1.0`): https://github.com/RedSugarMilkTea108303/lanward-releases/releases/latest
- Support: 108303love@gmail.com

## Overview

- Single `.NET 10` executable writing daily local JSONL logs (no external database or cloud account required).
- Agentless router DNS mode (UDP 53) for logging watchlist domains and unknown LAN IPs across any OS.
- Optional Windows tray agent for USB insertion events, active process timeline, and AD GPO / WinRM deployment.
- No keylogging or silent screenshots; sensitive window titles are masked before transmission.

## Verification (SHA-256)

Verify downloaded `.zip` archives against `LanWard-SHA256SUMS.txt` published alongside each release:

```powershell
Get-FileHash .\LanWard-Community-v1.1.0-win-x64.zip -Algorithm SHA256
```

## Licensing

Community edition is free for up to 5 PCs (DNS forwarding is never throttled). Annual seat tiers (15 / 30 / 150 PCs) use offline ECDSA P-256 keys; details are on https://lanward.pages.dev.
