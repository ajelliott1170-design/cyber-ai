# Cyber AI + Trickster

**Cyber AI** is a self-hosted home network security monitor. It runs on your own Windows PC, and you can view it from the **Trickster** Android app or a web browser on your home network.

This repository provides the official downloads. Get the latest files from the [Releases](../../releases) page.

## What you get

- **Cyber AI for Windows**: an installer that includes everything needed to run, including its own Python 3.12 runtime.
- **A 2-step setup wizard**: create your admin account, and Cyber AI configures your network and secure HTTPS connection for you.
- **QR-code phone pairing**: pair Trickster by scanning a QR code shown on the PC. The phone finds the PC automatically on your Wi-Fi and verifies its security certificate.
- **Trickster for Android**: a signed app that shows your Cyber AI dashboard, device scan, findings, and alerts.
- Secure user accounts, a desktop monitor with a system tray icon, network traffic monitoring, and self-repair.

Everything stays on your own network.

## Requirements

- Windows 10 or 11 (64-bit)
- Android 8.0 or newer
- The PC and phone on the **same Wi-Fi** network

## Quick start

1. Download `CyberAI-Setup-1.5.0.exe` from [Releases](../../releases) and run it. The installer is not code-signed yet, so if Windows SmartScreen appears, click **More info**, then **Run anyway**.
2. Complete the 2-step setup wizard, then open **Pair Phone (QR)** from the Cyber AI monitor or its tray icon.
3. Download `trickster-v1.6.0-release.apk` to your Android phone and install it (allow installs from your browser or file manager if asked).
4. Open Trickster and scan the QR code shown on the PC.

## Verify your downloads (SHA-256)

| File | SHA-256 |
|---|---|
| `CyberAI-Setup-1.5.0.exe` | `8e17d25c13a2aa9b7027b6cb8eead12c78059b4095f401ccdab2d6bcbde520ce` |
| `trickster-v1.6.0-release.apk` | `ad6d607b20758186e3f27d8b3942451a3249a551f4e85bcb006c87c6be4f683a` |

On Windows, run `Get-FileHash <file> -Algorithm SHA256` in PowerShell and compare.

## Security and privacy

Only monitor networks and devices you own or are allowed to check. Don't expose Cyber AI directly to the internet.
