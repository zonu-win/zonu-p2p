# Zonu P2P Complete User Guide & Button Reference

> Official offline-mirrored guide for **Zonu P2P v1.0.0** by **Zonu.Win**.  
> Interactive Web Edition: [https://p2p.zonu.win/guide](https://p2p.zonu.win/guide)

This guide covers all **8 core modules** in Zonu P2P so every user can immediately understand every tab, toggle, and control.

---

## Table of Contents

1. [Connect & Share (Normal User)](#1-connect--share-normal-user)
2. [Saved Links](#2-saved-links)
3. [Live Website Test & Saved Websites](#3-live-website-test--saved-websites)
4. [Live Broadcast & Remote Camera Studio](#4-live-broadcast--remote-camera-studio)
5. [Engine Settings & Browser File Manager](#5-engine-settings--browser-file-manager)
6. [Optional Advanced User Mode](#6-optional-advanced-user-mode)
7. [About, Privacy & Built-In User Guide](#7-about-privacy--built-in-user-guide)
8. [Security & Privacy Guarantees](#8-security--privacy-guarantees)

---

## 1. Connect & Share (Normal User)

Your primary workspace for instant local or worldwide folder sharing.

- **Folder Picker:** Select any local directory on your PC to share directly (no copying or uploading).
- **Start / Stop Local Server:** Starts or stops the local Rust HTTP server on your Wi-Fi / LAN IP only. Ideal for fast transfers inside your home or office network.
- **Start / Stop Tunnel:** Launches or disconnects the Single Shared Cloudflare Quick Tunnel for worldwide HTTPS access. If the Local Server is offline, starting the tunnel starts it automatically. Stopping the tunnel immediately closes public internet access while keeping LAN access alive.
- **Temporary vs Permanent Mode:**
  - **Temporary:** Fast one-off link for quick sharing; refreshes when the tunnel restarts.
  - **Permanent:** Generates a fixed decentralized Nostr-backed URL (`https://p2p.zonu.win/#...`) that stays the same even if your IP or tunnel changes.
- **Save to Saved Links:** Store a permanent link so you can reuse, organize, and toggle it ON/OFF anytime.
- **QR Code, Copy & Open in Browser:** Instant mobile scanning and desktop verification.
- **Live Network Activity:** Real-time status monitoring for active connections and transfers.

---

## 2. Saved Links

Manage multiple permanent folder shares from a single dashboard.

- **Custom Branding per Link:** Assign custom names, accent colors, and uploaded avatars to distinguish client or project folders.
- **Drag-and-Drop Reordering:** Arrange cards in your preferred order.
- **Live ON / OFF Switches:** Toggle individual saved links online or offline instantly over the shared tunnel.
- **Per-Link Engine Settings:** Override global permissions (preview, upload, ZIP download, Upload-Only Mode) for any specific link.
- **Per-Link Password Lock & Admin Note:** Protect individual links with a custom password, display a contact note for visitors, or disable the Global Default Password with one click.
- **Safe Link Regeneration:** Regenerating a unique link triggers a confirmation warning explaining that the previous URL will stop working permanently.
- **JSON Import / Export:** Back up or migrate all your Saved Links cleanly as JSON.

---

## 3. Live Website Test & Saved Websites

Host local static web builds directly from your PC as clean live preview URLs — no file manager interface is exposed to visitors.

- **Supported Builds:** Plain HTML/CSS/JS, React, Vite, Next.js static exports, and other static output folders.
- **Independent Controls:** Dedicated **Start / Stop Local Server** and **Start / Stop Tunnel** buttons, mirroring Connect & Share.
- **Hosting Options:**
  - **SPA Fallback (`index.html`):** Routes client-side paths cleanly for React/Vue/Vite single-page apps.
  - **Clean URLs:** Serves `/about` cleanly from `about.html` or `about/index.html`.
  - **No-Cache Dev Mode:** Ensures clients always see your latest edits without stale browser caches.
  - **Clear Cache:** Flush cached preview responses on demand.
- **Temporary & Permanent Links:** Share disposable quick previews or save permanent client preview links to **Saved Websites**.
- **Saved Websites:** Manage saved sites with QR codes, quick browser launch, copy buttons, ON/OFF switches, and **JSON Import / Export**.

---

## 4. Live Broadcast & Remote Camera Studio

Turn phones, tablets, or external cameras into a live multi-camera broadcast and remote shooting studio directly over your single shared tunnel — zero app installation required on camera devices.

- **Phone Live Mode vs PC Control Mode:** Camera operators choose whether the phone runs in **Phone Live Mode** (recordings save locally on the phone; PC views live preview) or **PC Control Mode** (PC remotely triggers photo captures and video recordings that save straight to your computer).
- **Multi-Camera Grid & Smart Device Naming:** Connect multiple devices simultaneously with automatic layout fitting, unique device naming, manual orientation controls, WebRTC streaming with WebSocket relay fallback, and disconnect/reconnect controls.
- **Two-Way Talk Mic & Audience Live Share:** Enable the muted-by-default **Talk Mic** from PC to speak directly to connected camera operators, or share a clean **Audience Live Link** for viewers.
- **Battery-Saver & Full-Screen HUD Mode:** Mobile camera view includes battery-friendly streaming optimizations and double-tap full-screen clean HUD mode.
- **Captures Gallery & Format Controls:** Browse captured photos and videos in a File Manager-style gallery with built-in media playback. Configure output video format (`MP4`, `WebM`, `MKV`, `AVI`), photo format (`JPG`, `PNG`, `WebP`), resolution, and quality in Broadcast Settings.
- **Saved Broadcasts:** Save permanent broadcast links with custom passwords, expiration rules, and **JSON Import / Export**.

---

## 5. Engine Settings & Browser File Manager

Recipients install nothing — every shared folder opens in a responsive browser-based file manager with PWA install support and native mobile back-button navigation.

- **Rich Browser Previews & Pro Media Player:** Built-in slideshow photo viewer, multi-language video audio track switcher, persistent volume across videos and audio, embedded audio cover art, optional watermark toggle (including fullscreen), and PDF preview.
- **ZIP Folder Downloads:** Visitors can download entire folders as ZIP archives with one click.
- **Drag-and-Drop Uploads:** Let clients or teammates upload files directly into your shared folder.
- **Upload-Only Mode:** Hides your existing files from visitors while still permitting uploads and new folder creation. Turning Upload-Only Mode **OFF** automatically restores your previous permission toggles.
- **Global Default Password & Admin Note:** Apply a baseline password across links and customize the contact message shown on the lock screen.
- **Custom Branding + Tagline:** Personalize the browser portal title and subtitle.
- **Desktop Utilities:** Minimize to **System Tray** while shares remain active, silent zero-flash **Start with Windows**, and kernel-atomic single-instance protection.

---

## 6. Optional Advanced User Mode

Toggle **Advanced User Mode** ON from the sidebar when you need expiring links, user accounts, approvals, or paid access portals. Turn it OFF anytime to keep the interface clean — existing saved links keep enforcing their configured rules.

### Share Links (Dynamic Expiring Links)
- **One-Time Links:** Automatically expire and delete after use or expiration window.
- **Time-Based Links:** Set durations (hours, days, weeks, months) with **pause/resume timers** when toggled OFF/ON.
- **User-Based Links:** Limit maximum distinct users, duration, and max opens per user.
- **Save Rule Promotion:** Promote any active Share Link directly into **Saved Links** to keep it permanently.
- **Auto-Hide When Empty:** The Share Links tab stays hidden when no dynamic links exist, keeping the sidebar tidy.

### User Control
- **Active User Dashboard:** Monitor active users, per-link usage, approvals, suspensions, and blocks.
- **Multi-Device Limits:** Restrict how many devices a single user can sign in from.
- **Per-Link Approval & All-Link VIP:** Paying for or receiving approval for Link A unlocks **only Link A**. Admins can explicitly grant **All-Link VIP** (Always Approve) when a user should access every link they hold.
- **International Demo Data:** Demo entries automatically clear once real users arrive.

### Payments & 6-View Payment Login Portal Designer
- **Multi-Currency Payment Gateways:** Supports USD, EUR, GBP, CNY, RUB, and more, plus custom payment methods with uploaded icons and **webhook auto-activation**.
- **6 Customizable Portal Views** with preloaded templates, layout editing, Google sign-in config, custom API hooks, and JSON Import/Export:
  1. **Login Page**
  2. **Registration Page**
  3. **Payment Checkout Page**
  4. **Contact Form Builder**
  5. **Thank You / Confirmation Page**
  6. **404 / Expired Link Page**

---

## 7. About, Privacy & Built-In User Guide

Everything is available offline inside the desktop app under **About**:
- Offline searchable **User Guide** mirroring [https://p2p.zonu.win/guide](https://p2p.zonu.win/guide)
- Privacy Policy & Freeware License Terms
- System Architecture overview & Release Changelog

---

## 8. Security & Privacy Guarantees

- **Zero Telemetry:** No analytics, telemetry, or background tracking.
- **Zero Cloud Uploads:** Files stream directly from your device to visitors over LAN/Wi-Fi or an encrypted Cloudflare Tunnel.
- **Strict Path Sandboxing:** Blocks directory traversal and hides OS/system files.
- **Per-Link Isolation:** Passwords, approvals, and payments remain strictly scoped per link.
- **Verified Binaries:** Verify every download against [`../SHA256SUMS.txt`](../SHA256SUMS.txt) or [`https://p2p.zonu.win/version.json`](https://p2p.zonu.win/version.json).

---

<div align="center">

[← Back to README](../README.md) · [Architecture →](./ARCHITECTURE.md) · [FAQ →](./FAQ.md)

</div>
