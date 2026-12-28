# Frequently Asked Questions (FAQ)

Detailed answers to common questions about **Zonu P2P v1.0.0** by **Zonu.Win**.

---

### 1. Is Zonu P2P really free? Is it open source?
Zonu P2P is **100% Freeware** — free forever for both personal and commercial use with zero ads, zero subscriptions, and zero file-size limits. The desktop application is **closed-source**; this GitHub repository distributes official compiled releases, documentation, SHA-256 checksums, and issue tracking only. See [`../LICENSE`](../LICENSE) for full terms.

### 2. Do receivers need to install Zonu P2P or create an account?
**No.** Recipients open your shared link directly in any modern browser on **Windows, macOS, Linux, Android, or iOS**. No downloads, plugins, or sign-ups are required to browse, preview, download, upload, or view live websites.

### 3. Does Zonu P2P upload my files to a cloud server?
**No.** All files and static websites stay on your PC and stream directly to visitors over your local Wi-Fi/LAN or an encrypted Cloudflare Tunnel. Zero bytes are stored on Zonu.Win servers.

### 4. What is the difference between Local Server and Tunnel?
- **Local Server** serves your folder or website strictly on your Wi-Fi / LAN IP (ultra-fast, offline-friendly, private to your local network).
- **Tunnel** attaches the Single Shared Cloudflare Quick Tunnel for worldwide HTTPS access from anywhere in the world.

You can start or stop both controls independently. Turning **Stop Tunnel** off immediately ends public internet access while keeping your Local Wi-Fi share running.

### 5. How does the Single Shared Cloudflare Tunnel handle multiple links, websites, and broadcasts?
Instead of launching a separate tunnel process for each link, Zonu P2P runs **one shared `cloudflared` process** and routes traffic internally via a Rust Axum reverse router. Main Sharing, Saved Links, Live Website Test, Saved Websites, Live Broadcast, and Advanced Share Links all run concurrently through that single tunnel cleanly with strict route isolation.

### 6. How do Branded Short Links & Permanent Links work without a central database or Workers?
Branded 14-character `#` short links (`https://p2p.zonu.win/#s/...`, `#w/...`, `#c/...`, `#v/...`) and full 64-character permanent links use a 100% static resolver (zero Cloudflare Workers) backed by **8 live public Nostr relays** (`wss://relay.damus.io`, `wss://nos.lol`, `wss://relay.primal.net`, `wss://relay.snort.social`, `wss://nostr.mom`, `wss://offchain.pub`, `wss://nostr.oxtr.dev`, `wss://relay.nostr.wirednet.jp`). Whenever your tunnel restarts, Zonu P2P automatically publishes the new endpoint to those relays so your permanent URL remains unchanged.

### 7. Can I show a client my local React, Vite, or Next.js website before deploying?
**Yes.** Use **Live Website Test** to point directly at your build folder (e.g., `dist/` or `out/`). Enable **SPA Fallback**, **Clean URLs**, and **No-Cache Dev Mode** for clean client previews with zero file manager UI exposed.

### 8. How does Upload-Only Mode work?
When **Upload-Only Mode** is enabled in Engine Settings (or overridden per Saved Link), visitors can drag-and-drop uploads and create folders, while your existing host files remain completely hidden. Turning it OFF automatically restores your previous permission toggles.

### 9. If a user pays for Link A, can they open Link B?
**No.** Payments and approvals in **Advanced User Mode** are strictly scoped per link for security. A user who pays for or is approved on Link A will still be prompted on Link B—unless an admin explicitly enables **All-Link VIP** (Always Approve) for that user inside **User Control**.

### 10. Which Windows edition should I download: Setup, MSI, or Portable?
| Edition | File | Recommended For |
| --- | --- | --- |
| **Setup Installer (.exe)** | `zonu-p2p-setup.exe` (3.73 MB) | Most home/office Windows users (Start Menu shortcut, clean install/uninstall, optional autostart). |
| **MSI Installer (.msi)** | `zonu-p2p.msi` (5.62 MB) | Managed IT environments, enterprise deployment, and Group Policy distribution. |
| **Portable Standalone (.exe)** | `zonu-p2p-portable.exe` (9.56 MB) | Running directly from any folder or USB drive with zero installation. |

### 11. How do I verify my downloaded file is authentic?
Check its SHA-256 hash in PowerShell and compare it against [`../SHA256SUMS.txt`](../SHA256SUMS.txt) or [`https://p2p.zonu.win/version.json`](https://p2p.zonu.win/version.json):

```powershell
Get-FileHash .\zonu-p2p-setup.exe -Algorithm SHA256
Get-FileHash .\zonu-p2p.msi -Algorithm SHA256
Get-FileHash .\zonu-p2p-portable.exe -Algorithm SHA256
```

### 12. Are macOS, Linux, and Android native apps available?
**Windows 10/11 (x64)**, **Linux x64** (`.deb`, `.rpm`, `.AppImage`), and **Android Universal (ARM64 + ARMv7)** (`.apk`) are all officially available today (`v1.0.0`). **macOS Universal (`.dmg`)** is coming soon. Meanwhile, visitors on macOS, iOS, and every other platform can already use the browser-based Web Receiver, Live Website previews, and Live Broadcast camera/audience links right now.

### 13. How does Live Broadcast & Remote Camera Control work?
Open **Live Broadcast** in Zonu P2P to generate a secure camera link. Any phone or device opens that link in a browser (no install needed) and streams live to your PC over your single shared tunnel. Operators can stay in **Phone Live Mode** (local recordings on phone) or switch to **PC Control Mode** so the host PC can remotely capture photos, record videos directly into **Captures Gallery**, speak via two-way **Talk Mic**, or share a view-only **Audience Live Link**.

---

<div align="center">

Still have a question? Email [info@zonu.win](mailto:info@zonu.win) or open an issue on [GitHub Issues](https://github.com/zonu-win/zonu-p2p/issues).

[← Back to README](../README.md) · [User Guide →](./USER_GUIDE.md) · [Architecture →](./ARCHITECTURE.md)

</div>
