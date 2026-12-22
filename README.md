<div align="center">

# Zonu P2P

**Direct P2P file sharing & live static website hosting straight from your PC.**

[![Version](https://img.shields.io/badge/version-1.0.0-2563eb.svg)](https://github.com/zonu-win/zonu-p2p/releases)
[![Platform](https://img.shields.io/badge/platform-Windows%2010%2F11%20x64-0284c7.svg)](https://p2p.zonu.win/download)
[![License](https://img.shields.io/badge/license-100%25%20Freeware-16a34a.svg)](./LICENSE)
[![Built With](https://img.shields.io/badge/built%20with-Rust%20%2B%20Tauri%20v2-ea580c.svg)](https://p2p.zonu.win/)
[![Privacy](https://img.shields.io/badge/telemetry-Zero%20Tracking-7c3aed.svg)](./SECURITY.md)

[Official Website](https://p2p.zonu.win/) · [Downloads](https://p2p.zonu.win/download) · [User Guide](https://p2p.zonu.win/guide) · [GitHub Releases](https://github.com/zonu-win/zonu-p2p/releases) · [Report Issue](https://github.com/zonu-win/zonu-p2p/issues)

</div>

---

> **Official Distribution Repository:** This repository hosts official **Zonu P2P** binary releases, documentation, SHA-256 checksums, and issue tracking only. Zonu P2P is **100% Freeware** (free for personal and commercial use, closed-source desktop application).

## Downloads (Windows 10/11 x64)

Download official builds from the [Official Website](https://p2p.zonu.win/download) or [GitHub Releases](https://github.com/zonu-win/zonu-p2p/releases):

| Package | Filename | Size | SHA-256 |
| --- | --- | --- | --- |
| **Setup Installer (.exe)** | `zonu-p2p-setup.exe` | 2.91 MB (3,050,389 bytes) | `775385DF8BDF9EF1D1DEB86DDAD182794604A3C7E51AC2F1BB424075758CBF92` |
| **MSI Installer (.msi)** | `zonu-p2p.msi` | 4.57 MB (4,796,416 bytes) | `5D88ACF39CAD4B5F1FFB6652230DE879E2226EFA3BDE63A2D6E1BA4E9374A1FE` |
| **Portable Standalone (.exe)** | `zonu-p2p-portable.exe` | 7.44 MB (7,797,760 bytes) | `F50167BFC8783C720C62CC83F733FAE8A90FD84F68C2A3B97A36EB3C2168FDFC` |

### Verify Checksums (PowerShell)

Compare your downloaded file against [`SHA256SUMS.txt`](./SHA256SUMS.txt) or [`https://p2p.zonu.win/version.json`](https://p2p.zonu.win/version.json):

```powershell
Get-FileHash .\zonu-p2p-setup.exe -Algorithm SHA256
Get-FileHash .\zonu-p2p.msi -Algorithm SHA256
Get-FileHash .\zonu-p2p-portable.exe -Algorithm SHA256
```

## Key Features

- **Direct P2P Folder Sharing** — Serve any local folder directly from your PC over Local Wi-Fi and one shared Cloudflare Tunnel with zero cloud uploads or storage limits.
- **Independent Server & Tunnel Controls** — Start or stop the Local Server and public Tunnel separately for both file sharing and live website hosting.
- **Permanent Nostr Links & Saved Links** — Save permanent shareable links with optional password protection, one-time links, time-limited links, user-based limits, pause/resume timers, and JSON export/import.
- **Live Website Test & Saved Websites** — Host local static websites directly from disk for instant client previews, complete with cache clear, QR codes, permanent website links, and JSON export/import.
- **Optional Advanced Access Control** — Toggleable Advanced Mode with User Management (per-link approval, always-approve, device limits, block/suspend), customizable Login/Registration Portal, Payment Methods & Checkout designer, Contact Form builder, Thank-You pages, and custom 404 Expired Link designer.
- **Lightweight & Private** — Native Rust + Tauri v2 desktop app with System Tray background sharing, optional Start with Windows, built-in offline User Guide, and zero telemetry.

## Platform Roadmap

| Platform | Status | Formats |
| --- | --- | --- |
| **Windows 10/11 (x64)** | Available (`v1.0.0`) | Setup `.exe`, `.msi`, Portable `.exe` |
| **macOS** | Planned | Universal `.dmg` |
| **Linux** | Planned | `.AppImage`, `.deb`, `.rpm` |
| **Android** | Planned | `.apk` |

Recipients on **macOS, Linux, iOS, and Android** can already access shared files and websites right away using the built-in browser-based Web Receiver—no app installation required.

## Support & Contact

- **Documentation:** [https://p2p.zonu.win/guide](https://p2p.zonu.win/guide)
- **Bug Reports & Feature Requests:** [GitHub Issues](https://github.com/zonu-win/zonu-p2p/issues)
- **Email & Security Reports:** [info@zonu.win](mailto:info@zonu.win)
- **Publisher:** Zonu.Win (Zonu Organisation)

## License

Zonu P2P is distributed as **100% Freeware** — free for personal and commercial use. See [`LICENSE`](./LICENSE) for full terms.
