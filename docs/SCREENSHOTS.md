# Zonu P2P Visual Walkthrough & Screenshots

A complete 22-screen tour of **Zonu P2P v1.0.0** — covering the Windows desktop host app (file sharing, permanent links, live website hosting, Live Broadcast & Remote Camera Studio, optional Advanced User Mode, payments, portal design, engine settings, runtime diagnostics), the **Mobile Camera Studio**, and the **Built-In Web File Manager** that receivers open in any browser with zero installation.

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

## 13. Web File Manager — Overview, Drag & Drop Upload & Folder ZIP (Light Mode)

![Web File Manager — Light Mode Overview](../.github/assets/screenshots/13-web-file-manager-overview.png)

- **Zero-Install Receiver Portal** — Opens directly in any desktop or mobile browser (Windows, macOS, Linux, Android, iOS) with a live `LIVE` status badge and host `Sharing Device` indicator.
- **Smart Category Sidebar** — Automatically classifies shared content with live item counts across **`All Files`**, **`Folders`**, **`Photos`**, **`Videos`**, **`Audio`**, **`Documents`**, **`Archives`**, **`Code`**, and **`Others`**.
- **Top Action Bar** — Instant filename/folder search (`Search files or folders...`), **List / Grid View** switcher, **`New Folder`** creator, **`Upload`** button, **Light / Dark Theme** toggle, and custom **Admin Profile** badge.
- **Direct Streaming Upload Zone** — Collapsible **`Drag & Drop files here or click to upload`** panel streams multi-file uploads straight to the host folder with zero cloud intermediary.
- **Folder Actions & Session Cache** — Every folder row provides **`Open`**, **`Files`** (direct folder download without ZIP), and **`ZIP`** (on-the-fly streaming ZIP archive), alongside a live **`Session Cache Active`** indicator that auto-purges when the share stops.

---

## 14. Web File Manager — List View with Thumbnails, Preview & Direct Download

![Web File Manager — List View](../.github/assets/screenshots/14-web-file-manager-list-view.png)

- **Rich Tabular File Rows** — Displays crisp inline image thumbnails, full filenames, modification timestamps, and exact file sizes (`MB` / `KB`).
- **One-Click `Preview` & `Download`** — Visitors can inspect images, PDFs, text/code files, or stream videos/audio inline via **`Preview`**, or save the original file at full speed via **`Download`** (automatically hidden/protected when the host disables downloads in Protected View).
- **Live Permission Sync** — Respects host toggles (`Allow file preview`, `Allow file downloads`, `Allow file uploads`, `Allow file deletion`, and `Upload-Only Mode`) immediately without reloading.

---

## 15. Web File Manager — Audio Category & Card Grid View

![Web File Manager — Audio Category Grid](../.github/assets/screenshots/15-web-file-manager-audio-grid.png)

- **Focused Media Filtering** — Selecting **`Audio`** in the sidebar instantly filters the directory to audio tracks (e.g., `M4A`, `MP3`, `WAV`, `OGG`) and shows the live filtered counter (`0 folders · 2 files`).
- **Card Grid Layout & Inline Player** — Clean card layout displaying format labels, exact file sizes, a quick-preview eye button that launches the built-in touch-friendly audio player, and a full-width **`Download`** button.
- **Full Unicode & International Filename Support** — Cleanly renders multilingual filenames (including Bengali, CJK, Cyrillic, and Latin scripts) without garbled characters.

---

## 16. Web File Manager — Dark Mode & Photo Gallery Grid

![Web File Manager — Dark Mode Photo Gallery](../.github/assets/screenshots/16-web-file-manager-photos-dark.png)

- **High-Contrast Dark Mode** — One-click theme toggle switches the entire Web File Manager (sidebar, upload dropzone, search bar, cards, and media viewers) to a comfortable dark palette.
- **Visual Photo Gallery Grid** — Selecting **`Photos`** in Grid View transforms the portal into a responsive high-resolution thumbnail gallery (`PNG`, `JPG`, `WebP`, `GIF`, `SVG`), complete with quick-preview lightbox icons, format/size metadata, and instant **`Download`** buttons.

---

## 17. Live Broadcast & Remote Camera Studio

![Live Broadcast & Remote Camera Studio](../.github/assets/screenshots/17-live-broadcast-studio.png)

- **Dual Worldwide HTTPS Broadcast Links** — Generates separate encrypted **`Camera Studio Link (Open on Phone)`** and **`Live Viewer Link (Share with Audience)`** URLs with quick **`Copy`**, **QR Code**, **Share**, and **Open** actions.
- **Temporary & Permanent Modes** — Switch between instant disposable broadcast links and permanent Nostr-backed channels via **`Save Permanent Broadcast`**.
- **Security & Studio Settings** — Configure **`Global Lock`**, output video/photo formats & quality in **`Broadcast Settings`**, and launch the live monitor with **`Open Live Mode →`**.
- **Live Broadcast Flow Diagram** — Real-time status pipeline showing **`Camera Studio → Host PC Hub → Live Audience`**, **`Connected Cameras`**, **`Broadcast Tunnel`**, and **`Live Viewers`**.

---

## 18. Live Mode — Phone Live Mode Preview

![Live Mode — Phone Live Mode Preview](../.github/assets/screenshots/18-live-mode-phone-live.png)

- **Multi-Camera Live Grid** — Monitor multiple connected devices simultaneously in an auto-fitting responsive grid with automatic smart device naming (e.g., `Xiaomi 2109119DG`), resolution/orientation readout (`720p · Portrait`), and one-click **`Share Live`** audience sharing.
- **Privacy-First `Phone Live Mode`** — Displays live video preview on PC while keeping camera recordings local to the phone until the operator switches to PC Control on their device.
- **Live Controls** — Includes two-way **`Talk Mic`**, manual orientation/rotation, audio mute/unmute, fullscreen view, refresh, and **`Disconnect`** (moves paused devices to the **`Disconnected`** tab for instant reconnect).

---

## 19. Live Mode — PC Control Active (Remote Shooting)

![Live Mode — PC Control Active](../.github/assets/screenshots/19-live-mode-pc-control.png)

- **Remote Capture Straight to PC** — When the phone operator enables **`PC Control Active`**, the desktop host unlocks **`Photo → PC`** and **`Record → PC`** controls that save captures directly into your computer's Captures Gallery.
- **Remote Camera Hardware Controls** — Toggle front/rear lens with **`Flip`**, control phone torch with **`Flash`**, and communicate live using the muted-by-default two-way **`Talk Mic`**.

---

## 20. Live Mode — Captures Gallery (File Manager View)

![Live Mode — Captures Gallery](../.github/assets/screenshots/20-live-mode-captures-gallery.png)

- **File Manager-Style Media Gallery** — Browse all remotely captured photos and videos with **`All Files`**, **`Photos`**, and **`Videos`** category tabs, live **`Storage Used`** readout, and one-click **`Open Folder`**.
- **Search, Sort & Built-In Media Player** — Filter captures by name, sort by **`Newest First`**, toggle **Grid / List View**, and play videos or inspect photos directly in the built-in full-featured player.

---

## 21. Saved Broadcasts

![Saved Broadcasts](../.github/assets/screenshots/21-saved-broadcasts.png)

- **Permanent Multi-Camera Channels** — Create persistent broadcast channels via **`+ New Permanent Broadcast`** or back up/migrate configurations with JSON **`Import` / `Export`**.
- **Smart Filter Tabs** — Filter channels across **`All`**, **`Online`**, **`Offline`**, **`Protected`**, and **`Custom Rules`**.
- **Per-Channel Controls** — Each card displays branded **`p2p.zonu.win/#...`** Camera & Audience links with individual Copy/QR/Share/Open buttons, **`Open Camera`**, **Edit**, **Delete** (with confirmation), and an instant **ON/OFF** switch.

---

## 22. Mobile Camera Studio (Zero-Install Phone Browser UI)

<p align="center">
  <img src="../.github/assets/screenshots/22-mobile-camera-studio.jpg" alt="Mobile Camera Studio — Phone Browser UI" width="320" />
</p>

- **Native-Style Mobile Camera HUD** — Opens directly in any mobile browser (Android / iOS) with zero app install and PWA install support, featuring a clean top bar with **`LIVE`** status badge, live session timer, viewer counter, **Flash/Torch**, **Mic**, **Fullscreen / Clean HUD Mode**, and **Settings** controls.
- **Phone-Controlled Security (`LIVE MODE` vs `PC CONTROL`)** — Switch between **`LIVE MODE`** (keeps PC remote controls locked and saves local recordings on the phone) and **`PC CONTROL`** (grants the host PC remote photo/video capture) directly from the phone—remote devices can never override this toggle.
- **Full Shooting Controls** — Smooth **`1.0x` Zoom** slider, instant front/rear **Camera Flip**, dedicated **Photo Shutter** and **Video Record** buttons, and battery-optimized streaming.

---

<div align="center">

[← Back to README](../README.md) · [User Guide →](./USER_GUIDE.md) · [Architecture →](./ARCHITECTURE.md) · [FAQ →](./FAQ.md)

</div>
