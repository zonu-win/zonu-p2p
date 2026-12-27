# Changelog

All notable changes to **Zonu P2P** by **Zonu.Win** are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased] - 2026-12-27

### Added
- **Live Broadcast & Remote Camera Studio** — Connect multiple phones or cameras via a zero-install browser link over the single shared tunnel, with **Phone Live Mode** and **PC Control Mode**, remote photo capture & video recording, two-way **Talk Mic**, **Audience Live Share**, auto-fitting multi-camera grid with manual orientation, battery-saver & full-screen HUD mode, **Captures Gallery** with full built-in media player, configurable video (`MP4`, `WebM`, `MKV`, `AVI`) and photo (`JPG`, `PNG`, `WebP`) formats & quality, and **Saved Broadcasts** with JSON Import/Export.
- **Branded 14-Character `#` Short Links & 8 Live Nostr Relays** — Clean branded links (`https://p2p.zonu.win/#s/...`, `#w/...`, `#c/...`, `#v/...`) powered by a 100% static zero-Worker resolver and 8 live public Nostr relays (`relay.damus.io`, `nos.lol`, `relay.primal.net`, `relay.snort.social`, `nostr.mom`, `offchain.pub`, `nostr.oxtr.dev`, `relay.nostr.wirednet.jp`).
- **Upgraded Web File Manager & Media Player** — Slideshow photo viewer, multi-language video audio track switcher, persistent volume across videos and audio, embedded audio cover art, optional watermark toggle (works in fullscreen too), mobile hardware back-button navigation, and PWA install prompt support.
- **Native Android App Architecture** — Bundled native `cloudflared`, native Android folder picker, foreground keep-alive service, and mobile system-bar insets.

### Fixed & Improved
- **Silent Zero-Flash Windows Autostart** — Auto-starting on Windows boot launches directly into the System Tray with zero window or taskbar flash.
- **Windows Kernel Single-Instance Mutex & Clean Startup Registration** — Atomic kernel mutex prevents Portable and Installed copies from launching simultaneously on boot, and eliminates duplicate `HKLM`/`HKCU` startup registry entries.
- **Strict Tunnel-Root Isolation** — Visiting the bare shared tunnel root no longer exposes unrelated modules; every file share, website preview, and live broadcast route is strictly isolated.

## [1.0.0] - 2026-12-22

### Added
- **Direct P2P Folder Sharing** — Serve any local folder straight from your PC over Local Wi-Fi and a single shared Cloudflare Tunnel with zero cloud uploads.
- **Independent Local Server & Tunnel Controls** — Separate buttons to start or stop the Local Server and the public Tunnel independently for both file sharing and live website hosting.
- **Permanent Nostr Links & Saved Links** — Save permanent shareable links with optional expiration rules, one-time links, time-limited links, user-based access limits, pause/resume timers, and JSON export/import.
- **Live Website Test & Saved Websites** — Host local static websites live directly from disk with browser preview, cache clear, QR codes, permanent website links, and JSON export/import.
- **Optional Advanced Access Control** — Toggleable Advanced Mode featuring User Management (per-link approval, always-approve, device limits, block/suspend), customizable Login/Registration Portal, Payment Methods & Checkout Page designer, Contact Form builder, Thank-You pages, and custom 404 Expired Link designer.
- **Desktop Utilities & Zero Telemetry** — Native Rust + Tauri v2 desktop app with System Tray background sharing, optional Start with Windows, built-in offline User Guide, and zero analytics or background tracking.
- **Official Windows x64 Packages** — Released as Setup Installer (`zonu-p2p-setup.exe`), MSI Installer (`zonu-p2p.msi`), and Portable Standalone (`zonu-p2p-portable.exe`).
