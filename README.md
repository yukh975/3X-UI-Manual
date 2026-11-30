# 3X-UI Manual

🇬🇧 English · 🇷🇺 [Русский](README.ru.md)

User manual for the [3x-ui](https://github.com/MHSanaei/3x-ui) panel — a comprehensive user guide written for panel **v3.12.0**.

> **Read-only mirror.** This GitHub repository is a one-way mirror — the manual's source lives in a private GitLab and is pushed here automatically, so it's always up to date. Found an error or inaccuracy? Please [open an Issue](https://github.com/yukh975/3X-UI-Manual/issues). **Pull requests are not accepted** (they're closed automatically) — fixes are made at the source.

## Contents

| File | Language | Format |
| --- | --- | --- |
| **[3X-UI-MANUAL.en.md](3X-UI-MANUAL.en.md)** · [PDF](pdf/3X-UI-MANUAL.en.pdf) | 🇬🇧 English | Markdown + PDF |
| **[3X-UI-MANUAL.ru.md](3X-UI-MANUAL.ru.md)** · [PDF](pdf/3X-UI-MANUAL.ru.pdf) | 🇷🇺 Русский | Markdown + PDF |

## What's new in 3.12.0

3.12.0 updates Xray-core, adds multiple WireGuard devices per client, shows client usage and change history, and supports remote node restarts. Check the Xray template and geodata schedule before upgrading. The changes below are relative to 3.11.0.

### Changes in section 1 — Introduction, Requirements, and Installation

- **§ 1.3.** Upgrade checks and migrations.

### Changes in section 2 — Panel login and access security

- **§ 2.1.** Web sessions and login rate limiting.

### Changes in section 3 — Overview / Dashboard

- **§ 3.8.** Network interface and chart time range.
- **§ 3.9.** Public address detection.

### Changes in section 4 — Inbounds: creation and common parameters

- **§ 4.6.** Keep client usage during scheduled inbound resets.

### Changes in section 5 — Protocols

- **§ 5.9.** Multiple WireGuard devices per client.
- **§ 5.12.** MTProto IP tracking and enforcement.

### Changes in section 6 — Transport (Stream Settings)

- **§ 6.7.** Separate XHTTP download endpoint.
- **§ 6.10.** S3-compatible XDRIVE storage.

### Changes in section 7 — Connection Security: TLS, XTLS, and REALITY

- **§ 7.4.** Automatic REALITY target replacement.

### Changes in section 8 — Clients

- **§ 8.1.** Client usage and change history.
- **§ 8.4.** Append external links in bulk.
- **§ 8.5.** Columns, status colors and node client speed.

### Changes in section 9 — Client groups

- **§ 9.4.** Host rules for client groups.

### Changes in section 10 — Subscriptions (Subscription)

- **§ 10.2.** Subscription rate limits and HWID bans.
- **§ 10.3.** Subscription balancer diagnostics.
- **§ 10.5.** QR code format selection.

### Changes in section 11 — Xray: routing, outbounds, DNS, and extensions

- **§ 11.4.** AmneziaWG import, Dialer Proxy and Freedom settings.
- **§ 11.6.** DNS server ordering.
- **§ 11.11.** Socket validation and configuration diagnostics.

### Changes in section 12 — Nodes (multi-panel, master/slave)

- **§ 12.4.** Node throughput and online counts.
- **§ 12.5.** Remote Xray and panel restarts.

### Changes in section 13 — Panel Settings

- **§ 13.2.** Follow system theme.
- **§ 13.7.** Traffic webhook interval, restarts and node timeout.
- **§ 13.9.** Built-in MCP with API token scopes.

### Changes in section 14 — Telegram Bot

- **§ 14.2.** Individual QR codes and setup guides.
- **§ 14.5.** WeCom and webhook delivery.

### Changes in section 16 — Operations: backups, logs, updating, CLI

- **§ 16.7.** Web Base Path in the console menu.

---

Created from an analysis of the panel's source files. Yuriy Khachaturian ([yukh.net](https://yukh.net))

_Licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)._
