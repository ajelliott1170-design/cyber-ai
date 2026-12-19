# Cyber AI + Trickster

**Cyber AI** is a self-hosted home network security monitor. It runs on your own Windows PC, and you can view it from the **Trickster** Android app or a web browser on your home network.

This repository provides the official downloads. Get the latest files from the [Releases](https://github.com/ajelliott1170-design/cyber-ai/releases) page. The newest release is always at [github.com/ajelliott1170-design/cyber-ai/releases/latest](https://github.com/ajelliott1170-design/cyber-ai/releases/latest).

## What you get

- **Cyber AI for Windows** (`CyberAI-Setup-1.8.0.exe`): an installer that includes everything needed to run, including its own Python 3.12 runtime.
- **A setup wizard**: create your admin account, and Cyber AI configures your network and secure HTTPS connection for you.
- **QR-code phone pairing**: pair Trickster by scanning a QR code shown on the PC. The phone finds the PC on your Wi-Fi and verifies its security certificate. If you set up remote access, the QR code also carries your remote address.
- **Remote access**: optional Tailscale or Cloudflare Tunnel support so you can reach your dashboard from your phone when you're away from home.
- **Trickster for Android** (`trickster-v1.8.1-release.apk`): a signed app that shows your Cyber AI dashboard, device scan, findings, and alerts.
- A desktop monitor with a system tray icon, an update checker, a Health & Network tab, tray alerts, diagnostics export, network traffic monitoring, and self-repair.

## Requirements

- Windows 10 or 11 (64-bit)
- Android 8.0 or newer
- For pairing on your home network, the PC and phone on the **same Wi-Fi** network

## Quick start

1. Download `CyberAI-Setup-1.8.0.exe` from [Releases](https://github.com/ajelliott1170-design/cyber-ai/releases) and run it. The installer is not code-signed yet, so if Windows SmartScreen appears, click **More info**, then **Run anyway**.
2. Complete the setup wizard, then open **Pair Phone (QR)** from the Cyber AI monitor or its tray icon.
3. Download `trickster-v1.8.1-release.apk` to your Android phone and install it (allow installs from your browser or file manager if asked).
4. Open Trickster and scan the QR code shown on the PC.

## Verify your downloads (SHA-256)

| File | SHA-256 |
|---|---|
| `CyberAI-Setup-1.8.0.exe` | `af8acbd8710ec8e83921fe0c6d3a84b4454360a94afadf861dae0aa2ac2c0e29` |
| `trickster-v1.8.1-release.apk` | `79e56c21e2bf788bd9ecfd0e9a4ba2bd771cce71d76b4e6bf9066cf50127b1dc` |

On Windows, run `Get-FileHash <file> -Algorithm SHA256` in PowerShell and compare. Each release also includes a `SHA256SUMS.txt` file.

## Security and privacy

Only monitor networks and devices you own or are allowed to check. Don't expose Cyber AI directly to the internet; for access away from home, use a private tunnel such as Tailscale or Cloudflare Tunnel that you control.
