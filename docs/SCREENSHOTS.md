# Zonu P2P Visual Walkthrough & Screenshots

A complete screen-by-screen tour of **Zonu P2P v1.0.0** — covering file sharing, permanent links, live website hosting, optional Advanced User Mode, payments, portal design, engine settings, and runtime diagnostics.

---

## 1. Connect & Share (Light Mode)

![Connect & Share — Light Mode](../.github/assets/screenshots/01-connect-and-share-light.png)

- **Shared Folder Selector (`Change Folder`)** — Pick any local folder on your PC to stream directly without uploading to the cloud.
- **Advanced User Toggle** — Switch Advanced User Mode ON/OFF right from the main screen to reveal or hide `Share Links`, `Users`, `Payments`, and `Payment Login`.
- **Independent Primary Controls (`Stop Local Server` / `Stop Tunnel`)** — Control LAN/Wi-Fi serving and the worldwide Cloudflare HTTPS tunnel separately.
- **Worldwide Link Panel** — Switch between `Temporary` and `Permanent`, choose link access mode (`Standard`, `One-Time`, `Time-Based`, `User-Based`), monitor Nostr relay sync (`LIVE · Synced to permanent link (3 relays)`), and use quick actions (`Copy`, `Save`, `Lock`, `QR Code`, `Share`, `Open in Browser`).
- **Local Wi-Fi Link Panel** — Instant `This PC` (`http://127.0.0.1:8000`) and `Wi-Fi / LAN` URLs with per-link Copy, QR Code, and Open buttons.
- **Live Network Flow** — Real-time visualizer tracking `Your Device → Local Wi-Fi → Worldwide`, plus live local stream status, public tunnel status, and connected user count.

---

## 2. Connect & Share (Dark Mode & Compact Sidebar)

![Connect & Share — Dark Mode & Compact Sidebar](../.github/assets/screenshots/02-connect-and-share-dark.png)

- **Full Dark Mode Theme** — High-contrast low-glare dark interface synced across every tab, panel, and modal.
- **Collapsible Icon-Only Sidebar** — Toggle the sidebar into a compact rail for more workspace while keeping every module, theme switch, Support, and Developer Website button one click away.

---

## 3. Saved Links

![Saved Links](../.github/assets/screenshots/03-saved-links.png)

- **Permanent Multi-Folder Management** — Keep multiple fixed URLs (`https://p2p.zonu.win/#...`) organized in a clean grid.
- **Header Actions** — Create with **`+ New Permanent Link`**, or back up and restore all cards with JSON **`Import` / `Export`**.
- **Per-Card Controls** — Drag-and-drop reorder handle, custom color avatar badge, individual **ON/OFF** switch, folder path display, fixed link, **`Copy`**, **QR Code**, **Share**, **Open**, **Edit**, and **Delete**.
- **Performance Tip Banner** — Helpful reminder to switch off unused simultaneous connections on lower-end PCs.

---

## 4. Edit Saved Link Modal

![Edit Saved Link Modal](../.github/assets/screenshots/04-edit-saved-link.png)

- **Custom Branding** — Click **`Upload Photo`** for a custom avatar or pick an accent color swatch.
- **Name, Note & Folder Location** — Rename links, add descriptions, and re-point folders via **`Browse`**.
- **Unique Permanent Link (`New Link`)** — Regenerate a fresh permanent address anytime with built-in confirmation warning.
- **Link Access Modes** — Choose between **`No Password`**, **`Global Default`**, **`Custom`**, or **`Login`**.
- **Link Expiry / Timer** — Keep the link permanently active or enable an optional expiry timer.
- **Per-Link Rules (`Engine Default` vs `Custom Rules`)** — Override global settings individually for downloads, file preview, uploads, **Upload-Only Mode**, deletion, folder ZIP download, non-ZIP folder download, hidden/system file filtering, Engine & Runtime Info, and Host Device Profile.

---

## 5. Live Website Test

![Live Website Test](../.github/assets/screenshots/05-live-website-test.png)

- **Automatic Build Detection** — Detects `SPA / Vite / React Build` folders and displays `Entry File`, `Total Files`, `Site Size`, and `Cache Version`.
- **Independent Controls** — Dedicated **`Clear Cache`**, **`Stop Local Server`**, and **`Start Tunnel`** buttons.
- **Direct Buyer Link (Public)** — Share clean `Temporary` or `Permanent` live preview URLs powered by the single shared Cloudflare tunnel (no extra tunnel process needed).
- **Local Testing URLs** — Test locally on `This PC` (`http://127.0.0.1:5500/`) or mobile devices over `Wi-Fi / LAN`.
- **Hosting & Cache Options** — Configure port (`5500`), **`No-Cache Dev Mode`**, **`SPA Routing Fallback`**, and **`Clean URLs (.html)`**.
- **Live Request Monitor** — Inspect HTTP status codes, served paths, MIME types, and file sizes in real time with **`Clear Website Cache & Log`**.

---

## 6. Saved Websites

![Saved Websites](../.github/assets/screenshots/06-saved-websites.png)

- **Permanent Client Previews** — Store multiple static website folders with fixed permanent addresses.
- **Header Actions** — **`+ New Saved Website`** and JSON **`Import` / `Export`**.
- **Per-Website Controls** — Individual **ON/OFF** switch, color badge, folder path, fixed URL, **`Copy`**, **QR Code**, **Open**, **Edit**, and **Delete**.

---

## 7. Share Links (Advanced User Mode)

![Share Links](../.github/assets/screenshots/07-share-links.png)

- **Dynamic Rule-Based Links** — Quickly create **`+ One-Time`**, **`+ Time-Based`**, and **`+ User-Based`** expiring links.
- **Filter Tabs** — View **`All`**, **`One-Time`**, **`Time-Based`**, or **`User-Based`** links with live counts.
- **Live Countdown & Pause/Resume** — Cards show remaining time badges (`7d left`, `23h 58m left`) and **ON/OFF** switches that pause/resume timers.
- **Auto-Cleanup** — Expired links are removed automatically, and each card supports **`Copy`**, **QR Code**, **Share**, **`Edit`**, and **Delete**.

---

## 8. Users & Access Control

![Users & Access Control](../.github/assets/screenshots/08-users-and-access.png)

- **Live Metric Cards** — At-a-glance counts for **`Live Online`**, **`Active Users`**, **`Pending`**, **`Paid`**, **`Suspended`**, and **`Blocked`**.
- **Management Sub-Tabs** — Navigate **`Overview & Links`**, **`All Users`**, **`Pending Approval`**, **`Paid Users`**, **`Suspended & Blocked`**, and **`User Settings`**.
- **Per-Link User Breakdown** — Click any link card to inspect and manage users scoped strictly to that link.
- **Data Tools** — **`+ Add User`**, **`Remove Demo`**, **`Clear All`**, and JSON **`Import` / `Export`**.

---

## 9. Payments & Gateways

![Payments & Gateways](../.github/assets/screenshots/09-payments-and-gateways.png)

- **17 Built-In Popular Gateways** — Organized across **`All Methods`**, **`Mobile Banking`**, **`Bank Transfer`**, **`Cards & Global`** (`Visa / Mastercard`, `PayPal`, `Wise`, `Stripe`, `Payoneer`), **`Crypto & USDT`**, and **`Custom Methods`**.
- **Search & Live Toggles** — Filter by method, currency, or account and enable/disable gateways instantly.
- **Custom Icons (`Edit & Icon`)** — Upload your own PNG, JPG, SVG, or WebP logo for any gateway or create entries with **`+ Add Custom Payment`**.
- **Backup & Reset** — JSON **`Import` / `Export`** and confirmation-protected **`Reset Defaults`**.

---

## 10. Payment Login Portal Designer

![Payment Login Portal Designer](../.github/assets/screenshots/10-payment-login-portal.png)

- **Unified 6-Step Flow Bar** — Connects `1. Login / Register → 2. Payment Page → 3. API Verify → 4. Auto-Activate → 5. Thank You Page → 6. 404 Expired`.
- **10 Distinct Layout Templates** — Structurally unique designs including **Emerald Glass**, **Split Showcase**, **Hero Banner**, **Executive Dark**, **Full Bleed Panel**, **Accent Side Rail**, and more.
- **Complete Sub-Tabs** — **`Templates`**, **`Design & Content`**, **`Live Preview`**, **`Google & APIs`**, **`Contact Form`**, **`Payment Page`**, **`Thank You Page`**, and **`404 Page`**.
- **Customization & Sync** — **`Fine-Tune Design`** controls, active style readout, JSON **`Import` / `Export`**, and **`Reset`**.

---

## 11. Engine & Settings

![Engine & Settings](../.github/assets/screenshots/11-engine-settings.png)

- **Instant Live Changes** — Permission switches apply immediately to connected browsers without restarting the server.
- **Settings Sections** — **`Permissions`**, **`Display & Server`**, **`Desktop & Branding`**, **`Host Profile`**, and **`Engine Cache`**.
- **Access & Permission Toggles** — `Allow file downloads`, `Allow file preview`, `Allow file uploads`, **`Upload-Only Mode`** (hides host files while letting visitors upload), `Allow file deletion` (protected by default), `Allow folder ZIP download`, and `Allow folder download (without ZIP)`.

---

## 12. About & Updates

![About & Updates](../.github/assets/screenshots/12-about-and-specs.png)

- **Offline Documentation Suite** — Built-in **`About & Info`**, **`User Guide & Docs`**, **`Architecture`**, **`Privacy Policy`**, and **`Terms & Conditions`**.
- **Live App & Runtime Specifications** — Shows exact app version & edition, cached Cloudflare Tunnel Engine size (`53.4 MB`), current shared folder, live port/IP status, zero-logging privacy indicator, and `Tauri 2 · Rust (Axum + Tokio)` runtime stack.
- **Diagnostics & Support** — One-click **`Export Info (.txt)`**, **`Copy to Clipboard`**, official website links (`p2p.zonu.win`, `info@zonu.win`), and optional community **`Donate & Support Project`** button.

---

<div align="center">

[← Back to README](../README.md) · [User Guide →](./USER_GUIDE.md) · [Architecture →](./ARCHITECTURE.md) · [FAQ →](./FAQ.md)

</div>
