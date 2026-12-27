# Security Policy

## Supported Versions

Only the latest official release of **Zonu P2P** receives security updates and fixes.

| Version | Supported |
| ------- | --------- |
| 1.0.x   | Yes       |

## Reporting a Vulnerability

If you discover a security vulnerability in **Zonu P2P**, please **do not** open a public GitHub issue.

Instead, report it privately via email:

- **Email:** [info@zonu.win](mailto:info@zonu.win)
- **Subject:** `[Security] Zonu P2P Vulnerability Report`

Please include:
- A clear description of the issue and potential impact
- Steps to reproduce or a minimal proof of concept
- Your Zonu P2P version and Windows version

We aim to acknowledge reports within **48 hours** and provide updates until a fix is released.

## Binary Integrity Verification

Always verify downloaded executables against the official SHA-256 checksums published in [`SHA256SUMS.txt`](./SHA256SUMS.txt) and [`https://p2p.zonu.win/version.json`](https://p2p.zonu.win/version.json):

```powershell
# Windows (PowerShell)
Get-FileHash .\zonu-p2p-setup.exe -Algorithm SHA256
Get-FileHash .\zonu-p2p.msi -Algorithm SHA256
Get-FileHash .\zonu-p2p-portable.exe -Algorithm SHA256
```

```bash
# Linux / macOS
sha256sum zonu-p2p.deb zonu-p2p.rpm zonu-p2p.AppImage zonu-p2p.apk
```

Only download official binaries from:
- Official Website: https://p2p.zonu.win/download
- Official R2 Mirror: https://r2.zonu.win/
- Official GitHub Releases: https://github.com/zonu-win/zonu-p2p/releases

## Security & Privacy Architecture

- **Zero Telemetry:** No analytics, crash reporting beacons, or background tracking.
- **Direct Local Serving:** Shared files and static websites are served directly from your machine without uploading to Zonu.Win cloud servers.
- **Explicit User Control:** Local Server and public Tunnel controls are started and stopped manually.
- **Access Protection:** Supports password protection, link expiration rules, and optional login/user access controls.
