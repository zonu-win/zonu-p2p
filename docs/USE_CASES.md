# Zonu P2P Real-World Use Cases & Workflow Guides

Practical step-by-step workflows showing how developers, creators, freelancers, teams, and everyday users put **Zonu P2P** to work — with **zero cloud uploads**, **zero subscriptions**, and **zero recipient installation**.

---

## 1. Web Developers & Freelancers — Live Client Website Previews

Skip staging deployments when showing work-in-progress websites to clients or buyers.

1. Build your static site (`HTML/CSS/JS`, `React`, `Vite`, or `Next.js` static export) to `dist/` or `out/`.
2. Open **Live Website Test** and select that build folder.
3. Enable **SPA Routing Fallback**, **Clean URLs (.html)**, and **No-Cache Dev Mode** so every client refresh shows your latest edits.
4. Click **Start Tunnel** (or **Start Local Server** for on-site Wi-Fi review) and send the clean live preview link.
5. For recurring clients, save the project to **Saved Websites** so the same permanent URL works every sprint.

---

## 2. Video Editors, Photographers & Designers — Zero-Limit Media Delivery

Send multi-gigabyte raw footage, PSD/RAW galleries, or project archives straight from disk without waiting hours for cloud uploads.

1. Open **Connect & Share** and choose the delivery folder.
2. In **Engine & Settings**, verify **Allow file preview** and **Allow folder ZIP download** are ON (and keep **Allow file deletion** OFF).
3. Click **Start Tunnel** to generate a worldwide HTTPS link.
4. Clients preview videos, audio, photos, and PDFs directly in any browser (Windows, macOS, Linux, Android, iOS) and download individual files or entire folders as ZIP archives.

---

## 3. Offices, Studios & Home Networks — Gigabit Local Wi-Fi File Sharing

Move large backups, installers, or media between PCs, laptops, phones, and tablets on the same Wi-Fi/LAN without using internet bandwidth.

1. Open **Connect & Share** and pick your folder.
2. Click **Start Local Server** only (leave the public Tunnel stopped).
3. Share the **Wi-Fi / LAN URL** (`http://192.168.x.x:8000`) or let nearby phones scan the **QR Code**.
4. Transfers run directly over your local router at maximum LAN speed with zero external exposure.

---

## 4. Client Dropboxes & Submissions — Upload-Only Mode

Collect large deliverables, assignments, resumes, or media submissions without letting visitors browse your private files.

1. Select a destination folder in **Connect & Share** (or create a dedicated card in **Saved Links**).
2. Enable **Upload-Only Mode** in **Engine & Settings** or inside the link's **Custom Rules**.
3. Visitors can drag-and-drop uploads and create folders while all existing host files stay completely hidden.
4. When you turn **Upload-Only Mode** OFF later, Zonu P2P automatically restores your previous permission toggles.

---

## 5. Digital Creators, Tutors & Agencies — Gated & Paid Access Portals

Deliver paid courses, templates, design kits, or private client vaults with full access control.

1. Toggle **Advanced User Mode** ON from **Connect & Share**.
2. Create a **One-Time**, **Time-Based** (with pause/resume timer), or **User-Based** link—or protect a **Saved Link** with **`Login`**.
3. Configure payment methods in **Payments & Gateways** (17 built-in options + custom logos) and customize the 6-step flow in **Payment Login Portal** (`Login → Payment Page → API Verify → Auto-Activate → Thank You → 404 Expired`).
4. Manage approvals, multi-device limits, suspensions, and **All-Link VIP** access in **Users & Access**. Every payment and approval stays strictly isolated per link.

---

## 6. Always-On Project Vaults — Permanent Zero-Database Links

Give clients or teammates **one bookmarkable link** (`https://p2p.zonu.win/#...`) that stays the same even when your IP address or tunnel restarts.

1. Switch **Worldwide Link** from **Temporary** to **Permanent** and click **Save**.
2. Customize the card name, avatar photo, accent color, and password note inside **Saved Links**.
3. Whenever you toggle the card ON, Zonu P2P automatically publishes your live encrypted endpoint to 8 decentralized public Nostr relays—zero accounts, zero Workers, and zero central databases required.

---

## 7. Creators, Studios & Field Teams — Multi-Camera Live Broadcast & Remote Shooting

Use phones or tablets as wireless studio cameras with live PC monitoring, two-way communication, and direct-to-PC capture.

1. Open **Live Broadcast** and start your broadcast link (Temporary 14-char branded `#c/` link or Permanent saved broadcast).
2. Open the camera link on one or more phones (no app install needed) and select **Phone Live Mode** or **PC Control Mode**.
3. Watch all connected cameras in the auto-fitting **Live Mode** grid, switch orientation if needed, and toggle **Talk Mic** when you want to speak to the camera operator.
4. Capture photos or record videos remotely (saved directly into **Captures Gallery** in your chosen `JPG`/`PNG`/`WebP` or `MP4`/`WebM`/`MKV`/`AVI` format) or share an **Audience Live Link** with viewers.

---

<div align="center">

[← Back to README](../README.md) · [User Guide →](./USER_GUIDE.md) · [Architecture →](./ARCHITECTURE.md) · [FAQ →](./FAQ.md)

</div>
