<div align="center">

<img src=".github/assets/icon-512.png" alt="Zonu P2P Icon" width="96" height="96" />

# Zonu P2P

**Direct P2P file sharing, multi-camera live broadcast, permanent decentralized links & live static website hosting straight from your PC.**

[![Version](https://img.shields.io/badge/Version-v1.0.0-2563eb?style=for-the-badge)](https://github.com/zonu-win/zonu-p2p/releases)
[![Downloads](https://img.shields.io/github/downloads/zonu-win/zonu-p2p/total?style=for-the-badge&color=0ea5e9&label=Downloads)](https://github.com/zonu-win/zonu-p2p/releases)
[![Platforms](https://img.shields.io/badge/Platforms-Windows%20%7C%20macOS%20%7C%20Linux%20%7C%20Android-0284c7?style=for-the-badge)](https://p2p.zonu.win/download)
[![License](https://img.shields.io/badge/License-100%25%20Freeware-16a34a?style=for-the-badge)](./LICENSE)
[![Engine](https://img.shields.io/badge/Built%20With-Rust%20%2B%20Tauri%20v2-ea580c?style=for-the-badge&logo=rust&logoColor=white)](./docs/ARCHITECTURE.md)
[![Privacy](https://img.shields.io/badge/Telemetry-Zero%20Tracking-7c3aed?style=for-the-badge)](./SECURITY.md)

[What Is Zonu P2P?](#what-is-zonu-p2p) · [Use Cases](#what-can-you-use-zonu-p2p-for) · [Downloads](#cross-platform-downloads--availability) · [Screenshots](#interface--screenshots) · [Architecture](#how-it-works) · [FAQ](#frequently-asked-questions) · [Discussions](https://github.com/zonu-win/zonu-p2p/discussions) · [Official Website](https://p2p.zonu.win/)

<br />

<img src=".github/assets/banner.svg" alt="Zonu P2P — Cross-Platform Direct P2P File Sharing, Permanent Nostr Links & Live Website Hosting" width="100%" />

</div>

---

> [!NOTE]
> **Official Distribution Repository:** This repository hosts official **Zonu P2P** compiled releases, full documentation, SHA-256 verification checksums, and issue tracking only. **Zonu P2P** is **100% Freeware** — free forever for personal and commercial use, with **zero ads, zero telemetry, and zero cloud uploads**. Source code is closed and not distributed here.

---

## What Is Zonu P2P?

**Zonu P2P** is a lightweight, privacy-first **direct P2P file sharing and live static website hosting desktop app** built with **Rust (Tokio + Axum)** and **Tauri v2** by **Zonu.Win (Zonu Organisation)**. Instead of uploading gigabytes of files to third-party cloud storage or paying monthly tunnel subscriptions, Zonu P2P turns your own computer into a fast, secure, self-hosted sharing hub in one click.

Share any folder straight from your disk over **Local Wi-Fi (LAN)** for ultra-fast offline transfers, publish it worldwide over encrypted **HTTPS** using a **Single Shared Cloudflare Tunnel**, or turn phones and cameras into a **multi-camera Live Broadcast & Remote Shooting studio**—with no port forwarding, no account registration, and no file-size limits. With decentralized **Nostr-backed Permanent & Branded 14-char Short Links** (`https://p2p.zonu.win/#...`), clients and teammates get clean, 100% static, zero-database URLs that stay valid even after tunnel restarts or IP changes.

Designed as a **cross-platform ecosystem** for **Windows, macOS, Linux, and Android** (**Windows 10/11 `x64`**, **macOS Universal `Apple Silicon + Intel`**, **Linux `x64`**, and **Android Universal `ARM64 + ARMv7`** — all available now in `v1.0.0`), Zonu P2P requires **zero installation for receivers**: anyone can open your shared files, stream media, upload deliverables, or preview live websites directly inside any modern web browser.

### One Lightweight App Replacing Four Tools

| If you are looking for a free alternative to… | What Zonu P2P gives you instead |
| --- | --- |
| **WeTransfer / Google Drive / MEGA** | Direct P2P folder sharing straight from your disk with **0 MB cloud upload**, no file-size caps, in-browser media streaming, and ZIP downloads. |
| **LocalSend / Snapdrop / SHAREit** | Ultra-fast **Local Wi-Fi (LAN)** transfers plus **Worldwide HTTPS** sharing where receivers need **zero app installation** (works in any browser). |
| **ngrok / localtunnel / Surge** | Instant **Live Static Website Hosting** from any local folder with SPA fallback, Clean URLs, and **Nostr-backed Permanent Links** over one shared tunnel. |
| **IP Webcam / DroidCam / Iriun** | Browser-based **Multi-Camera WebRTC Live Broadcast** with hardware H.264 priority, two-way Talk Mic, Audience Live Share, and phone-authorized **PC Control** recording. |

---

## What Can You Use Zonu P2P For?

| Real-World Use Case | How Zonu P2P Helps |
| --- | --- |
| **Web Developers & Freelancers**<br /><sub>Live Client Website Previews</sub> | Host local `HTML/CSS/JS`, `React`, `Vite`, or `Next.js` static builds directly from disk with **SPA Routing Fallback**, **Clean URLs**, and **No-Cache Dev Mode**—share a clean live preview link with buyers without deploying to staging servers. |
| **Video Editors, Photographers & Designers**<br /><sub>Zero-Limit Folder Delivery</sub> | Deliver multi-gigabyte raw media, project folders, or ZIP archives straight from your drive with zero cloud upload wait and built-in browser preview for video, audio, images, and PDFs. |
| **Offices, Studios & Home Networks**<br /><sub>Gigabit Local Wi-Fi Transfers</sub> | Use the independent **Start Local Server** switch to transfer files across PCs, laptops, phones, and tablets over your local Wi-Fi/LAN—fast, private, and offline without using internet bandwidth. |
| **Client Dropboxes & Submissions**<br /><sub>Upload-Only Mode</sub> | Turn on **Upload-Only Mode** to collect large files, assignments, or client assets via drag-and-drop while keeping all existing files in your folder completely hidden. |
| **Digital Creators, Tutors & Agencies**<br /><sub>Gated & Paid File Access</sub> | Enable optional **Advanced User Mode** to issue **One-Time**, **Time-Based**, or **User-Based** expiring links, enforce logins & multi-device limits, and accept multi-currency payments with customizable checkout, Thank You, and 404 Expired pages. |
| **Always-On Project Vaults**<br /><sub>Permanent Zero-Database Links</sub> | Save fixed **Permanent Links** with custom avatars, colors, passwords, and ON/OFF switches so clients always use the same URL—no cloud accounts or databases required. |
| **Creators, Studios & Field Teams**<br /><sub>Multi-Camera Live Broadcast & Remote Shooting</sub> | Connect phones or cameras via a browser link for live multi-camera monitoring, **Phone Live Mode** or **PC Control Mode** remote photo/video capture, two-way **Talk Mic**, **Audience Live Share**, and a built-in **Captures Gallery**—all over your single shared tunnel. |

> Explore step-by-step workflows for every scenario in [`docs/USE_CASES.md`](./docs/USE_CASES.md).

---

## Cross-Platform Downloads & Availability

Download official, unmodified releases from the [Official Website](https://p2p.zonu.win/download) or [GitHub Releases](https://github.com/zonu-win/zonu-p2p/releases).

### Supported Platforms

| Platform | Status | Formats | Details |
| --- | :---: | --- | --- |
| **Windows 10/11 (`x64`)** | **Available (`v1.0.0`)** | Setup `.exe`, MSI `.msi`, Portable `.exe` | Official native desktop releases ready below. |
| **Linux (`x64`)** | **Available (`v1.0.0`)** | `.deb`, `.rpm`, `.AppImage` | Native packages for Ubuntu, Debian, Fedora, Arch & more. |
| **Android (`Universal — ARM64 + ARMv7`)** | **Available (`v1.0.0`)** | `.apk` | Native Tauri v2 Universal Android app with permanent release key & foreground keep-alive service. |
| **macOS** *(Apple Silicon & Intel)* | **Available (`v1.0.0`)** | Universal `.dmg` | Native Universal macOS desktop package (`aarch64` + `x86_64`). |
| **Web Receiver (All OSes)** | **Available Now** | Any Modern Browser | Recipients on Windows, macOS, Linux, Android & iOS need zero install. |

### Official `v1.0.0` Packages & SHA-256 Checksums

| Platform & Edition | Filename | Size | SHA-256 Checksum |
| --- | --- | --- | --- |
| **Windows Setup (`.exe`)** | [`zonu-p2p-setup.exe`](https://github.com/zonu-win/zonu-p2p/releases/download/v1.0.0/zonu-p2p-setup.exe) | 3.73 MB<br /><sub>3,916,405 bytes</sub> | `8F5F7D4B198C341E4DE5F1DCE5DFC138DD9549FB697E9F96C866FF1213E8E438` |
| **Windows MSI (`.msi`)** | [`zonu-p2p.msi`](https://github.com/zonu-win/zonu-p2p/releases/download/v1.0.0/zonu-p2p.msi) | 5.62 MB<br /><sub>5,890,048 bytes</sub> | `031D8338602C4208237618E5F8EE12D46BFB5E259318859585AA6AA50FE9C4CC` |
| **Windows Portable (`.exe`)** | [`zonu-p2p-portable.exe`](https://github.com/zonu-win/zonu-p2p/releases/download/v1.0.0/zonu-p2p-portable.exe) | 9.56 MB<br /><sub>10,025,984 bytes</sub> | `22623B4DC4CFEB45A06DC4D2A66B471419EAE7BC52E3E0A8A97A39454575F17E` |
| **macOS Universal (`.dmg`)** | [`zonu-p2p.dmg`](https://github.com/zonu-win/zonu-p2p/releases/download/v1.0.0/zonu-p2p.dmg) | 10.52 MB<br /><sub>11,034,295 bytes</sub> | `D9F6E9B7DBFC738ACD771D7054DBDDA9B8D47FEE5A0398F512A50693490FC232` |
| **Linux Debian / Ubuntu (`.deb`)** | [`zonu-p2p.deb`](https://github.com/zonu-win/zonu-p2p/releases/download/v1.0.0/zonu-p2p.deb) | 4.17 MB<br /><sub>4,373,756 bytes</sub> | `DC44B8382C5E1E951EBA4206F323B7FBC9A9C10140DC64D07732F6FDA8A6F05E` |
| **Linux Fedora / RHEL (`.rpm`)** | [`zonu-p2p.rpm`](https://github.com/zonu-win/zonu-p2p/releases/download/v1.0.0/zonu-p2p.rpm) | 4.22 MB<br /><sub>4,428,485 bytes</sub> | `702B7F2606C83E4F70BB3FC62A1DFCDC9614A3C8974215835A6BB800E151C089` |
| **Linux Portable (`.AppImage`)** | [`zonu-p2p.AppImage`](https://github.com/zonu-win/zonu-p2p/releases/download/v1.0.0/zonu-p2p.AppImage) | 80.58 MB<br /><sub>84,494,840 bytes</sub> | `849DF4F93F4C39C128B1918A7F732C41D2F9C88FC9AFCDDEE1441D55D381A503` |
| **Android Universal (`.apk`)** | [`zonu-p2p.apk`](https://github.com/zonu-win/zonu-p2p/releases/download/v1.0.0/zonu-p2p.apk) | 30.93 MB<br /><sub>32,431,972 bytes</sub> | `CCB8281C010C5D9ED044254BFBBBF534BC1DA818CBACA968E640199F8D662411` |

<details>
<summary><b>Verify Binary Integrity (PowerShell &amp; Linux SHA-256 Check)</b></summary>

<br />

Compare the output against [`SHA256SUMS.txt`](./SHA256SUMS.txt) or [`https://p2p.zonu.win/version.json`](https://p2p.zonu.win/version.json):

```powershell
# Windows (PowerShell)
Get-FileHash .\zonu-p2p-setup.exe -Algorithm SHA256
Get-FileHash .\zonu-p2p.msi -Algorithm SHA256
Get-FileHash .\zonu-p2p-portable.exe -Algorithm SHA256
```

```bash
# macOS
shasum -a 256 zonu-p2p.dmg

# Linux
sha256sum zonu-p2p.deb zonu-p2p.rpm zonu-p2p.AppImage zonu-p2p.apk
```

</details>

---

## Interface & Screenshots

Explore the real **Zonu P2P v1.0.0** desktop, Live Broadcast Studio, Mobile Camera Studio & Web File Manager interface — click any image to zoom, or open the [full 22-screen walkthrough (`docs/SCREENSHOTS.md`)](./docs/SCREENSHOTS.md).

### Connect & Share — Light & Dark Mode

<table>
  <tr>
    <td width="50%" align="center">
      <img src=".github/assets/screenshots/01-connect-and-share-light.png" alt="Connect & Share — Light Mode" /><br />
      <sub><b>Light Mode</b> — Shared Folder, Advanced User toggle, independent <code>Stop Local Server</code> / <code>Stop Tunnel</code>, Worldwide &amp; LAN links, and Live Network Flow.</sub>
    </td>
    <td width="50%" align="center">
      <img src=".github/assets/screenshots/02-connect-and-share-dark.png" alt="Connect & Share — Dark Mode & Compact Sidebar" /><br />
      <sub><b>Dark Mode &amp; Compact Sidebar</b> — High-contrast theme with collapsible icon-only navigation rail, Nostr relay sync badge, QR codes, and real-time status bar.</sub>
    </td>
  </tr>
</table>

### Live Website Test & Payment Login Portal

<table>
  <tr>
    <td width="50%" align="center">
      <img src=".github/assets/screenshots/05-live-website-test.png" alt="Live Website Test" /><br />
      <sub><b>Live Website Test</b> — Auto-detects Vite/React/SPA builds, independent LAN/Tunnel controls, <code>No-Cache Dev Mode</code>, <code>SPA Routing Fallback</code>, <code>Clean URLs</code>, and Live Request Monitor.</sub>
    </td>
    <td width="50%" align="center">
      <img src=".github/assets/screenshots/10-payment-login-portal.png" alt="Payment Login Portal Designer" /><br />
      <sub><b>Payment Login Portal Designer</b> — 6-step unified flow (<code>Login → Payment → API Verify → Auto-Activate → Thank You → 404</code>) with 10 distinct layout templates and Google/API integration.</sub>
    </td>
  </tr>
</table>

### Built-In Web File Manager (Zero-Install Receiver Portal)

<table>
  <tr>
    <td width="50%" align="center">
      <img src=".github/assets/screenshots/13-web-file-manager-overview.png" alt="Web File Manager — Light Mode & Folder Actions" /><br />
      <sub><b>Web File Manager (Light Mode)</b> — Zero-install browser portal with smart category filters (<code>All Files</code>, <code>Folders</code>, <code>Photos</code>, <code>Videos</code>, <code>Audio</code>, <code>Documents</code>, <code>Archives</code>, <code>Code</code>), Drag &amp; Drop multi-file streaming upload, <code>New Folder</code>, one-click <code>ZIP</code> download, and <code>Session Cache Active</code> indicator.</sub>
    </td>
    <td width="50%" align="center">
      <img src=".github/assets/screenshots/16-web-file-manager-photos-dark.png" alt="Web File Manager — Dark Mode Photo Gallery" /><br />
      <sub><b>Web File Manager (Dark Mode &amp; Photo Grid)</b> — High-contrast dark theme with responsive visual thumbnail gallery, instant category filtering, lightbox quick preview, format &amp; size badges, and direct full-speed downloads on any desktop or mobile browser.</sub>
    </td>
  </tr>
</table>

### Live Broadcast & Remote Camera Studio

<table>
  <tr>
    <td width="50%" align="center">
      <img src=".github/assets/screenshots/17-live-broadcast-studio.png" alt="Live Broadcast & Remote Camera Studio" /><br />
      <sub><b>Live Broadcast Studio</b> — Separate encrypted <code>Camera Studio Link</code> &amp; <code>Live Viewer Link</code>, <code>Temporary</code> / <code>Permanent</code> modes, <code>Global Lock</code>, <code>Broadcast Settings</code>, and real-time <code>Camera Studio → Host PC Hub → Live Audience</code> flow.</sub>
    </td>
    <td width="50%" align="center">
      <img src=".github/assets/screenshots/19-live-mode-pc-control.png" alt="Live Mode — PC Control Active Remote Shooting" /><br />
      <sub><b>Live Mode (PC Control Active)</b> — Monitor multiple connected phones &amp; cameras simultaneously in an auto-fitting live grid (<code>720p</code>) and remotely trigger <code>Photo → PC</code>, <code>Record → PC</code>, camera <code>Flip</code>, <code>Flash</code>, and two-way <code>Talk Mic</code> straight from your computer.</sub>
    </td>
  </tr>
</table>

### Explore All 22 Screens

<details>
<summary><b>Live Broadcast — Mobile Camera Studio, Phone Live Mode, Captures Gallery &amp; Saved Broadcasts (4 more screens)</b></summary>

<table>
  <tr>
    <td width="50%" align="center">
      <img src=".github/assets/screenshots/18-live-mode-phone-live.png" alt="Live Mode — Phone Live Mode Preview" /><br />
      <sub><b>Phone Live Mode Preview</b> — Privacy-first camera mode where recordings stay on the phone while PC monitors live, speaks via <code>Talk Mic</code>, or shares an <code>Audience Live</code> link.</sub>
    </td>
    <td width="50%" align="center">
      <img src=".github/assets/screenshots/20-live-mode-captures-gallery.png" alt="Live Mode — Captures Gallery" /><br />
      <sub><b>Captures Gallery (File Manager View)</b> — Browse remote photos and videos with <code>All Files</code>, <code>Photos</code>, and <code>Videos</code> filters, storage meter, <code>Open Folder</code>, search, and Grid/List switching.</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src=".github/assets/screenshots/21-saved-broadcasts.png" alt="Saved Broadcasts" /><br />
      <sub><b>Saved Broadcasts</b> — Manage permanent multi-camera channels with filter tabs (<code>All</code>, <code>Online</code>, <code>Offline</code>, <code>Protected</code>, <code>Custom Rules</code>), branded <code>p2p.zonu.win/#...</code> Camera &amp; Viewer links, ON/OFF switches, and JSON <code>Import</code>/<code>Export</code>.</sub>
    </td>
    <td width="50%" align="center">
      <img src=".github/assets/screenshots/22-mobile-camera-studio.jpg" alt="Mobile Camera Studio — Phone Browser UI" width="220" /><br />
      <sub><b>Mobile Camera Studio (Phone Browser UI)</b> — Zero-install native-style mobile camera HUD with <code>LIVE</code> timer, viewer count, flash/mic/fullscreen/settings toggles, zoom slider, and phone-locked <code>LIVE MODE</code> / <code>PC CONTROL</code> switcher.</sub>
    </td>
  </tr>
</table>

</details>

<details>
<summary><b>Built-In Web File Manager — List View &amp; Audio Grid (2 more screens)</b></summary>

<table>
  <tr>
    <td width="50%" align="center">
      <img src=".github/assets/screenshots/14-web-file-manager-list-view.png" alt="Web File Manager — List View with Thumbnails & Preview" /><br />
      <sub><b>File List View with Thumbnails</b> — Clean tabular view with live media thumbnails, timestamps, exact file sizes, instant inline <code>Preview</code>, and direct <code>Download</code> buttons alongside search and List/Grid view switching.</sub>
    </td>
    <td width="50%" align="center">
      <img src=".github/assets/screenshots/15-web-file-manager-audio-grid.png" alt="Web File Manager — Audio Category Grid View" /><br />
      <sub><b>Audio Category &amp; Card Grid View</b> — Smart category filtering isolates audio files (<code>M4A</code>, <code>MP3</code>, <code>WAV</code>, <code>OGG</code>) into clean cards with one-tap inline playback preview and direct download controls.</sub>
    </td>
  </tr>
</table>

</details>

<details>
<summary><b>Saved Links &amp; Per-Link Editor (2 screens)</b></summary>

<table>
  <tr>
    <td width="50%" align="center">
      <img src=".github/assets/screenshots/03-saved-links.png" alt="Saved Links" /><br />
      <sub><b>Saved Links</b> — Manage multiple permanent URLs with ON/OFF toggles, drag-and-drop ordering, custom colors, QR/Share/Copy actions, and JSON <code>Import</code>/<code>Export</code>.</sub>
    </td>
    <td width="50%" align="center">
      <img src=".github/assets/screenshots/04-edit-saved-link.png" alt="Edit Saved Link Modal" /><br />
      <sub><b>Edit Saved Link</b> — Upload custom photo/color badge, regenerate unique link, set <code>No Password / Global / Custom / Login</code>, optional expiry timer, and per-link rules.</sub>
    </td>
  </tr>
</table>

</details>

<details>
<summary><b>Saved Websites &amp; Dynamic Share Links (2 screens)</b></summary>

<table>
  <tr>
    <td width="50%" align="center">
      <img src=".github/assets/screenshots/06-saved-websites.png" alt="Saved Websites" /><br />
      <sub><b>Saved Websites</b> — Permanent client preview sites with fixed URLs, ON/OFF switches, QR codes, quick browser launch, and JSON <code>Import</code>/<code>Export</code>.</sub>
    </td>
    <td width="50%" align="center">
      <img src=".github/assets/screenshots/07-share-links.png" alt="Share Links" /><br />
      <sub><b>Share Links (Advanced Mode)</b> — Create <code>One-Time</code>, <code>Time-Based</code>, and <code>User-Based</code> links with live countdowns, pause/resume switches, and auto-deletion on expiry.</sub>
    </td>
  </tr>
</table>

</details>

<details>
<summary><b>Users &amp; Access Control + Payments &amp; Gateways (2 screens)</b></summary>

<table>
  <tr>
    <td width="50%" align="center">
      <img src=".github/assets/screenshots/08-users-and-access.png" alt="Users & Access Control" /><br />
      <sub><b>Users &amp; Access</b> — Track Live Online, Active, Pending, Paid, Suspended &amp; Blocked users with per-link breakdown cards, <code>+ Add User</code>, and JSON <code>Import</code>/<code>Export</code>.</sub>
    </td>
    <td width="50%" align="center">
      <img src=".github/assets/screenshots/09-payments-and-gateways.png" alt="Payments & Gateways" /><br />
      <sub><b>Payments &amp; Gateways</b> — 17 built-in methods (Mobile Banking, Bank, Cards/Global, Crypto/USDT), custom logo uploads (PNG/JPG/SVG/WebP), search, and JSON backup.</sub>
    </td>
  </tr>
</table>

</details>

<details>
<summary><b>Engine Settings &amp; About / Runtime Specs (2 screens)</b></summary>

<table>
  <tr>
    <td width="50%" align="center">
      <img src=".github/assets/screenshots/11-engine-settings.png" alt="Engine & Settings" /><br />
      <sub><b>Engine &amp; Settings</b> — Live browser portal permissions applied without restarting, including <code>Upload-Only Mode</code>, delete protection, preview, ZIP &amp; non-ZIP folder downloads.</sub>
    </td>
    <td width="50%" align="center">
      <img src=".github/assets/screenshots/12-about-and-specs.png" alt="About & Updates" /><br />
      <sub><b>About &amp; Updates</b> — Offline docs, privacy/terms, live runtime diagnostics (cached Cloudflare engine, port status, zero logging), <code>Export Info (.txt)</code>, and support links.</sub>
    </td>
  </tr>
</table>

</details>

<p align="center"><a href="./docs/SCREENSHOTS.md"><b>View Full 22-Screen Walkthrough &amp; Option Descriptions →</b></a></p>

---

## Why Zonu P2P?

| Capability | **Zonu P2P** | Cloud Storage (Drive / Dropbox) | Generic CLI Tunnels |
| --- | :---: | :---: | :---: |
| **Upload Wait / Storage Limit** | Zero — Direct from PC | Limited & slow uploads | Zero |
| **Receiver App / Account Needed** | No — Any browser | Often required | No |
| **Independent LAN & Public Tunnel Buttons** | Yes | No | Manual scripts |
| **Single Shared Tunnel for Multiple Links** | Yes (multiplexed) | N/A | 1 process per link |
| **Decentralized Permanent Links (No DB)** | Yes (Nostr relays) | Cloud links | Paid plans |
| **Built-In Live Static Website Preview** | Yes (SPA / Clean URLs) | No | Manual server |
| **Multi-Camera Live Broadcast & Remote Capture** | Yes (WebRTC + WS Relay) | No | No |
| **Upload-Only Drop Mode** | Yes (auto-restores toggles) | Paid / complex | No |
| **Optional Login, Payment & 404 Portal** | Yes (6 views) | No | No |
| **Zero Telemetry & Zero Ads** | Yes | No | Varies |
| **Cost** | **$0 Forever (Freeware)** | Freemium / Monthly | Freemium / Monthly |

---

## Complete Feature Overview (All 8 Modules)

| Module | What It Does |
| --- | --- |
| **1. Connect & Share** | Pick any local folder and share over **Local Wi-Fi (LAN)** or worldwide **HTTPS** with independent **Start/Stop Local Server** and **Start/Stop Tunnel** buttons, branded 14-char `#` Temporary & Permanent links, QR codes, and live network activity. |
| **2. Saved Links** | Manage multiple permanent folder shares with custom names, colors, uploaded avatars, drag-and-drop card ordering, per-link Engine Settings & Password Lock (+ Admin Contact Note), ON/OFF switches, safe link regeneration, and **JSON Import/Export**. |
| **3. Live Website Test & Saved Websites** | Serve local HTML/CSS/JS, React, Vite, or Next.js static builds as clean live buyer previews—no file manager UI exposed. Includes SPA Fallback, Clean URLs, No-Cache Dev Mode, Clear Cache, Temporary/Permanent links, QR codes, and **JSON Import/Export**. |
| **4. Live Broadcast & Remote Camera Studio** | Connect multiple phones/cameras via a clean browser link (zero app install) with **Phone Live Mode** and **PC Control Mode**, remote photo capture & video recording (configurable `MP4`/`WebM`/`MKV`/`AVI` & `JPG`/`PNG`/`WebP` + quality/FPS), two-way **Talk Mic**, **Audience Live Share**, auto-fitting multi-camera grid with manual orientation, battery-saver & full-screen HUD mode, **Captures Gallery** with built-in media player, and **Saved Broadcasts** with JSON Import/Export. |
| **5. Engine Settings & Browser File Manager** | Zero-install responsive web receiver (with PWA install support & mobile back-button navigation) featuring slideshow image viewer, multi-language video audio track switcher, persistent volume, audio cover art, optional watermark toggle, ZIP folder downloads, drag-and-drop uploads, **Upload-Only Mode** (hides host files & restores prior toggles when turned off), Global Default Password, Custom Branding + Tagline, silent zero-flash Windows autostart, and System Tray background sharing. |
| **6. Optional Advanced User Mode** | Toggleable **Share Links** (One-Time, Time-Based with pause/resume timer, User-Based limits, Save Rule promotion), **User Control** (multi-device limits, per-link approval & All-Link VIP access), **Multi-Currency Payments** (USD, EUR, GBP, CNY, RUB, etc. + webhook auto-activation), and a **6-View Portal Designer** (Login, Registration, Payment Checkout, Contact Form, Thank You, 404 Expired Page) with Google sign-in config & custom API hooks. |
| **7. Built-In About & Offline User Guide** | Full offline searchable User Guide, Privacy Policy, Freeware License Terms, Architecture overview, and Changelog inside the desktop app. |
| **8. Security & Privacy** | Path-traversal sandboxing, strict tunnel-root isolation, hidden/system file filtering, per-link password/payment/approval isolation, Windows kernel single-instance mutex, explicit user-started tunnels, zero analytics, and verified SHA-256 releases. |

---

## How It Works

```mermaid
flowchart LR
  subgraph PC["Your Windows PC (Zonu P2P v1.0.0)"]
    F["Local Folders\n& Static Websites"]
    R["Rust Engine\n(Tokio + Axum Router)"]
    LAN["Local Server\n(Wi-Fi / LAN IP)"]
    CF["Single Shared\ncloudflared Tunnel"]
  end

  N["Decentralized Nostr Relays\n(Permanent Link Index)"]
  U1["LAN Devices\n(Phones / PCs / TVs)"]
  U2["Worldwide Visitors\n(Any Browser)"]

  F --> R
  R --> LAN --> U1
  R --> CF --> U2
  R -. "Publishes Active URL" .-> N
  U2 -. "Resolves p2p.zonu.win/#..." .-> N
```

> Deep dive into tunneling, Nostr resolution, and security isolation in [`docs/ARCHITECTURE.md`](./docs/ARCHITECTURE.md).

---

## Quick Start (3 Steps)

### Share a Folder
1. Open **Zonu P2P** → **Connect & Share** and pick any local folder.
2. Click **Start Local Server** for instant Wi-Fi/LAN sharing, or **Start Tunnel** for a worldwide HTTPS link.
3. Copy the link or scan the **QR Code** from any phone or browser—switch to **Permanent** anytime to save it to **Saved Links**.

### Preview a Local Website Live
1. Open **Live Website Test** and choose your static build folder (`dist/`, `out/`, or any HTML/CSS/JS folder).
2. Enable **SPA Fallback** / **Clean URLs** / **No-Cache Dev Mode** as needed.
3. Click **Start Local Server** or **Start Tunnel** and send your client the clean live preview link.

---

## System Requirements & Technical Specs

| Specification | Details |
| --- | --- |
| **Target Platforms** | Windows 10/11 `x64`, macOS Universal (`Apple Silicon + Intel`), Linux `x64` & Android Universal `ARM64 + ARMv7` (`v1.0.0` live) |
| **Web Receiver Compatibility** | Windows, macOS, Linux, Android & iOS (any modern browser, zero install) |
| **Core Stack** | Rust (Tokio + Axum) + Tauri v2 + React + TypeScript + Tailwind CSS 4 |
| **Build Optimization** | Native binary (`opt-level = "z"`, full LTO, stripped symbols) |
| **Tunnel Engine** | Single globally cached `cloudflared` tunnel multiplexed across all modules (File Sharing, Live Website Test & Live Broadcast) |
| **Branded Short & Permanent Links** | 100% static `#` hash resolver (`p2p.zonu.win/#s/...`, `#w/...`, `#c/...`, `#v/...`, 14-char codes & 64-char permanent keys) — zero Workers, zero database |
| **Permanent Link Index** | 8 decentralized public Nostr relays (`relay.damus.io`, `nos.lol`, `relay.primal.net`, `relay.snort.social`, `nostr.mom`, `offchain.pub`, `nostr.oxtr.dev`, `relay.nostr.wirednet.jp`) |
| **Cloud Storage Required** | None (0 bytes uploaded to Zonu.Win servers) |
| **Telemetry / Analytics** | None (0 tracking requests) |
| **Publisher** | Zonu.Win (Zonu Organisation) |

---

## Platform Roadmap

| Platform | Status | Formats |
| --- | :---: | --- |
| **Windows 10/11 (`x64`)** | Available (`v1.0.0`) | Setup `.exe`, MSI `.msi`, Portable `.exe` |
| **Linux (`x64`)** | Available (`v1.0.0`) | `.deb`, `.rpm`, `.AppImage` |
| **Android (`Universal — ARM64 + ARMv7`)** | Available (`v1.0.0`) | `.apk` |
| **macOS** *(Apple Silicon & Intel)* | Available (`v1.0.0`) | Universal `.dmg` |

Visitors on **macOS, Linux, iOS, and Android** can already browse, preview, download, upload, and test live websites through any web browser—no installation required.

---

## Frequently Asked Questions

<details>
<summary><b>Is Zonu P2P free? Is it open source?</b></summary>

Yes, **100% Freeware** — free forever for personal and commercial use with zero ads or subscriptions. The desktop software is **closed-source**; this repository publishes official compiled releases, docs, checksums, and issue tracking only.

</details>

<details>
<summary><b>Do receivers need to install Zonu P2P or sign up?</b></summary>

No. Anyone with your link can open it straight in a desktop or mobile browser (Windows, macOS, Linux, Android, iOS).

</details>

<details>
<summary><b>Does stopping the Tunnel stop my Local Wi-Fi share?</b></summary>

No. **Start/Stop Local Server** and **Start/Stop Tunnel** are completely independent. Stopping the Tunnel closes public internet access immediately while your Local Wi-Fi/LAN share stays active.

</details>

<details>
<summary><b>Can I run multiple folders and live websites at the same time?</b></summary>

Yes. All modules—Main Sharing, Saved Links, Live Website Test, Saved Websites, Live Broadcast, and Advanced Share Links—share **one multiplexed Cloudflare Tunnel** with zero port conflicts.

</details>

<details>
<summary><b>Are payments and approvals isolated per link?</b></summary>

Yes. Paying for or receiving approval on Link A never unlocks Link B unless an admin explicitly enables **All-Link VIP** for that user in **User Control**.

</details>

<details>
<summary><b>Where can I report a bug or security vulnerability?</b></summary>

For general bugs or feature ideas, open a [GitHub Issue](https://github.com/zonu-win/zonu-p2p/issues). For security vulnerabilities, please email **[info@zonu.win](mailto:info@zonu.win)** privately (see [`SECURITY.md`](./SECURITY.md)).

</details>

Read all 13 detailed Q&As in [`docs/FAQ.md`](./docs/FAQ.md).

---

## Documentation Hub

| Document | Description |
| --- | --- |
| [`docs/USE_CASES.md`](./docs/USE_CASES.md) | Step-by-step real-world workflows (web preview, media delivery, LAN, dropbox, paid portals, live broadcast) |
| [`docs/USER_GUIDE.md`](./docs/USER_GUIDE.md) | Complete 8-module reference & button guide |
| [`docs/SCREENSHOTS.md`](./docs/SCREENSHOTS.md) | Full 22-screen visual walkthrough & option descriptions (Desktop App, Live Broadcast Studio, Mobile Camera Studio & Web File Manager) |
| [`docs/ARCHITECTURE.md`](./docs/ARCHITECTURE.md) | Rust engine, shared tunnel multiplexing, 8 Nostr relays & security layers |
| [`docs/FAQ.md`](./docs/FAQ.md) | 13 detailed answers on features, live broadcast, licensing, safety & verification |
| [`CHANGELOG.md`](./CHANGELOG.md) | Release history and `v1.0.0` highlights |
| [`SECURITY.md`](./SECURITY.md) | Vulnerability reporting & SHA-256 verification policy |
| [`SHA256SUMS.txt`](./SHA256SUMS.txt) | Official cryptographic checksums for all Windows, macOS, Linux & Android `v1.0.0` binaries |
| [`LICENSE`](./LICENSE) | 100% Freeware End-User License Agreement (EULA) |

---

<div align="center">

**Published by [Zonu.Win](https://p2p.zonu.win/) (Zonu Organisation)**  
Support & Security: [info@zonu.win](mailto:info@zonu.win) · Official Web Guide: [https://p2p.zonu.win/guide](https://p2p.zonu.win/guide)

<sub>© 2026 Zonu.Win (Zonu Organisation). All rights reserved.</sub>

</div>
