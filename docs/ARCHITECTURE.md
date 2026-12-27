# Zonu P2P Architecture

Zonu P2P is built as a lightweight, privacy-first native desktop application combining a **hardened Rust (Tokio + Axum)** backend with a **Tauri v2** native WebView shell and a thin, responsive React + TypeScript interface.

All core networking, file streaming, authentication, tunnel orchestration, and access-control rules execute natively in Rust (`opt-level = "z"`, full LTO, stripped symbols) — ensuring fast startup, minimal memory usage, and zero external runtime dependencies.

---

## High-Level Data Flow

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

---

## Core Architectural Principles

### 1. Independent Local Server & Tunnel Controls
Both **Connect & Share** (Main Folder Sharing) and **Live Website Test** give you two separate primary switches:

| Control | Behavior |
| --- | --- |
| **Start / Stop Local Server** | Starts or stops the local Rust HTTP server on your Wi-Fi / LAN IP only. No internet tunnel is spawned. Stopping the Local Server stops both LAN access and any attached public tunnel for that module. |
| **Start / Stop Tunnel** | Attaches or detaches the **Single Shared Cloudflare Quick Tunnel** for worldwide HTTPS access (automatically starts the Local Server if offline). Stopping the Tunnel immediately cuts off public internet access while keeping your Local Wi-Fi / LAN share running. |

### 2. Single Shared Cloudflare Tunnel Multiplexing
Rather than spawning a separate `cloudflared` process for every shared folder or website, Zonu P2P runs **one globally cached `cloudflared` tunnel** multiplexed through an internal Axum reverse router:

- **Connect & Share** (Main Folder Sharing)
- **Saved Links** (multiple permanent folder shares)
- **Live Website Test** (active static build preview)
- **Saved Websites** (multiple permanent website previews)
- **Live Broadcast & Saved Broadcasts** (multi-camera WebRTC + WebSocket relay streaming & audience viewing)
- **Advanced Share Links** (one-time, time-based, and user-based links)

All modules share that single tunnel simultaneously without port collisions, duplicate processes, or extra memory overhead. The `cloudflared` binary is downloaded once into a local cache and reused across sessions.

### 3. Decentralized Permanent & Branded Short Links (8 Nostr Relays, Zero Workers)
Temporary links change whenever a tunnel restarts. **Branded `#` Short Links & Permanent Links** solve this without central databases, user accounts, or serverless Workers:

- Branded hash formats: `https://p2p.zonu.win/#s/<14-hex>` (Folder Share), `#w/<14-hex>` (Website), `#c/<14-hex>` (Camera Broadcast), `#v/<14-hex>` (Audience View), plus full 64-character cryptographic permanent keys.
- When you start a tunnel or toggle a Saved Link, Saved Website, or Saved Broadcast live, Zonu P2P signs and publishes the active encrypted tunnel endpoint to **8 decentralized public Nostr relays**:
  - `wss://relay.damus.io`
  - `wss://nos.lol`
  - `wss://relay.primal.net`
  - `wss://relay.snort.social`
  - `wss://nostr.mom`
  - `wss://offchain.pub`
  - `wss://nostr.oxtr.dev`
  - `wss://relay.nostr.wirednet.jp`
- When a visitor opens your link, the 100% static browser page at `p2p.zonu.win` resolves the latest active endpoint directly from those relays and forwards them to your live HTTPS tunnel.

### 4. Zero-Cloud Direct Streaming
- Files and static websites are streamed directly from your disk to the visitor's browser.
- **Zero cloud uploads**, **zero storage quotas**, and **zero file-size caps** enforced by Zonu.Win servers.
- Recipients require zero installations — desktop and mobile browsers handle downloads, previews, ZIP bundles, uploads, and live websites natively.

---

## Security & Privacy Architecture

| Layer | Implementation |
| --- | --- |
| **Filesystem & Route Isolation** | Strict path-traversal sandboxing, automatic filtering of hidden/system files, and strict tunnel-root isolation so bare tunnel URLs never expose unrelated modules. |
| **Single-Instance & Silent Autostart** | Kernel-atomic Windows named mutex prevents duplicate Portable/Installed launches on boot, with zero-flash hidden System Tray startup. |
| **Password Protection** | Global Default Password Lock, Per-Link Custom Password Override, optional Admin Contact Note, and single-click lock disable per link. |
| **Scoped Advanced Access** | Payments and approvals are strictly scoped per link — paying for Link A never unlocks Link B unless an admin explicitly grants **All-Link VIP** access. |
| **Manual Exposure Control** | Local Server and public Tunnel controls are strictly user-initiated. |
| **Zero Telemetry** | Zero analytics SDKs, zero crash beacons, zero background tracking, and zero data collection. |
| **Release Integrity** | Every official Windows binary (`setup.exe`, `.msi`, `portable.exe`) ships with verified SHA-256 checksums in [`../SHA256SUMS.txt`](../SHA256SUMS.txt) and [`https://p2p.zonu.win/version.json`](https://p2p.zonu.win/version.json). |

---

<div align="center">

[← Back to README](../README.md) · [User Guide →](./USER_GUIDE.md) · [FAQ →](./FAQ.md)

</div>
