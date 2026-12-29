# Changelog

All notable changes to **Zonu P2P** by **Zonu.Win** are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.0] - 2026-12-27

First official public release of **Zonu P2P** for **Windows**, **macOS**, **Linux**, and **Android**.

### Added
- **Direct P2P Folder Sharing** — Serve any local folder straight from your device over Local Wi-Fi (LAN) and a Single Shared Cloudflare Tunnel with zero cloud uploads.
- **Independent Local Server & Tunnel Controls** — Separate buttons to start or stop the Local Server and the public Tunnel independently for both file sharing and live website hosting.
- **Live Broadcast & Remote Camera Studio** — Connect multiple phones or cameras via a zero-install browser link over the single shared tunnel, with **Phone Live Mode** and **PC Control Mode**, remote photo capture & video recording, two-way **Talk Mic**, **Audience Live Share**, auto-fitting multi-camera grid with manual orientation, WebRTC hardware H.264 preference, battery-saver & full-screen HUD mode, **Captures Gallery** with full built-in media player, configurable video (`MP4`, `WebM`, `MKV`, `AVI`) and photo (`JPG`, `PNG`, `WebP`) formats & quality, and **Saved Broadcasts** with JSON Import/Export.
- **Branded 14-Character `#` Short Links & 8 Live Nostr Relays** — Clean branded links (`https://p2p.zonu.win/#s/...`, `#w/...`, `#c/...`, `#v/...`, and 14-char encrypted permanent links) powered by a 100% static zero-Worker resolver and 8 live public Nostr relays (`relay.damus.io`, `nos.lol`, `relay.primal.net`, `relay.snort.social`, `nostr.mom`, `offchain.pub`, `nostr.oxtr.dev`, `relay.nostr.wirednet.jp`).
- **Saved Links & Live Website Test** — Save permanent folder shares and static website previews (HTML/CSS/JS, React, Vite, Next.js) with SPA Fallback, Clean URLs, No-Cache Dev Mode, Clear Cache, QR codes, and JSON Import/Export.
- **Upgraded Web File Manager & Media Player** — Slideshow photo viewer, multi-language video audio track switcher, persistent volume across videos and audio, embedded audio cover art, optional watermark toggle (works in fullscreen), Upload-Only Mode, mobile back-button navigation, and PWA install prompt support.
- **Optional Advanced Access Control** — Toggleable Advanced Mode featuring One-Time, Time-Based (pause/resume timer), and User-Based links, User Control (per-link approval, All-Link VIP, multi-device limits, block/suspend), multi-currency Payment Gateways, and a 6-view Portal Designer (Login, Registration, Payment Checkout, Contact Form, Thank You, 404 Expired Page).
- **Cross-Platform Official Packages** — Released for **Windows x64** (`zonu-p2p-setup.exe`, `zonu-p2p.msi`, `zonu-p2p-portable.exe`), **macOS Universal (Apple Silicon + Intel)** (`zonu-p2p.dmg`), **Linux x64** (`zonu-p2p.deb`, `zonu-p2p.rpm`, `zonu-p2p.AppImage`), and **Android Universal (ARM64 + ARMv7)** (`zonu-p2p.apk` signed with permanent release key, Android 14/15 foreground keep-alive service & R8 shrinking).

### Security & Stability
- **Silent Zero-Flash Windows Autostart & Single-Instance Mutex** — Launches cleanly into System Tray on boot and prevents duplicate Portable/Installed instances.
- **Strict Tunnel-Root Isolation & Path Sandboxing** — Canonical path-traversal protection, strict module route isolation, zero analytics, and zero telemetry.
