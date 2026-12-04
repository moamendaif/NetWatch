<h1 align="center">
  <img src="assets/icon.png" alt="" width="128"><br>
  NetWatch
</h1>

<p align="center"><b>Live network speed and the apps using it, right in your Mac's menu bar.</b></p>

<p align="center">
  <img src="assets/banner.png" alt="NetWatch — live network speed and the apps using it, right in your Mac's menu bar" width="100%">
</p>

<p align="center">
  <a href="https://github.com/moamendaif/NetWatch/releases/latest"><img src="https://img.shields.io/github/v/release/moamendaif/NetWatch?label=version&color=8A4DFF" alt="Latest version"></a>
  <img src="https://img.shields.io/badge/macOS-13%2B-3D5CFF" alt="macOS 13 or later">
  <img src="https://img.shields.io/badge/Apple%20Silicon-arm64-3D5CFF" alt="Apple Silicon">
  <img src="https://img.shields.io/badge/price-free-35E08A" alt="Free">
  <a href="https://github.com/moamendaif/NetWatch/releases"><img src="https://img.shields.io/github/downloads/moamendaif/NetWatch/total?color=FF3B5C" alt="Downloads"></a>
</p>

<p align="center">
  <a href="https://github.com/moamendaif/NetWatch/releases/latest/download/NetWatch.dmg"><b>⬇&nbsp; Download NetWatch for Mac</b></a>
  &nbsp;·&nbsp;
  <a href="#install">How to install</a>
  &nbsp;·&nbsp;
  <a href="https://moamendaif.github.io/apps/netwatch/">Website</a>
</p>

---

**NetWatch** is a small menu bar app that shows your Mac's live upload and download speed, and exactly which apps are using the network. Pause or quit any app in one click, and see how much data you used today and this month. No account, no ads, no tracking.

## Features

| | |
|---|---|
| **Live speed in the menu bar** | Upload in red, download in blue, with a *Meter*, *Bars* or *Wave* graph, or just the numbers. |
| **Per-app traffic** | See which apps are using the internet right now, and how fast. |
| **One-click control** | ⏸ Pause, ▶ resume or ✕ quit any app straight from the list. |
| **5-minute graph** | Upload and download for the last five minutes, with totals. |
| **Usage history** | Today's and this month's usage, plus the top apps of the day. |
| **Protected system parts** | macOS and network or security tools (like firewalls) can't be paused by mistake. |
| **Light, dark or auto** | Follows your Mac, or pick one. |
| **Launch at login** | Starts quietly with your Mac. No Dock icon. |

## Screenshots

<p align="center">
  <img src="assets/popovers.png" alt="NetWatch window in dark and light appearance" width="100%">
</p>

<p align="center">
  <img src="assets/menubar.png" alt="The four menu bar styles: Meter, Bars, Wave and Off" width="100%">
</p>

<sub>Screenshots use sample data.</sub>

## Install

1. **[Download NetWatch.dmg](https://github.com/moamendaif/NetWatch/releases/latest/download/NetWatch.dmg)** and open it.
2. Double-click **Install NetWatch.pkg**.
3. The first time, macOS may say it can't verify the developer. This is normal for apps that don't come from the App Store. Click **Done**, then open
   **System Settings → Privacy & Security**, scroll down and click **Open Anyway** next to NetWatch.
4. Follow the installer and approve once with Touch ID, Apple Watch or your password.
5. NetWatch opens by itself in the menu bar, next to the clock. Click it for details.

> **Requirements:** a Mac with Apple Silicon (M1 or later) running macOS 13 Ventura or later.

## Update

Download the latest version from [Releases](https://github.com/moamendaif/NetWatch/releases/latest) and install it the same way. Your settings and usage history are kept.

## Privacy and security

- **Your data stays on your Mac.** NetWatch makes no internet requests of its own and has no analytics. Usage history is saved only in `~/Library/Application Support/NetWatch`, readable by your user alone.
- **What the installer adds:**
  - `/Applications/NetWatch.app`
  - `/Library/PrivilegedHelperTools/netwatch-helper`, a small helper that lets NetWatch pause apps that have a system-level part, without asking for your password every time.
- **What the helper can do:** only pause, resume or quit apps that live in `/Applications`. It refuses macOS itself and any app with a system extension (firewalls, security tools). Every action is logged: open the **Console** app and search for `netwatch`.
- **No freezing left behind:** quitting NetWatch resumes every app it paused, even after a crash.

## Uninstall

1. Click NetWatch in the menu bar and press **Remove** next to *Admin helper installed* (asks for your password once).
2. Click **Quit NetWatch**.
3. Move `/Applications/NetWatch.app` to the Trash.
4. Optional: delete `~/Library/Application Support/NetWatch` to erase your usage history.

## FAQ

<details>
<summary><b>Why does macOS warn me when I open it?</b></summary>

NetWatch is not distributed through the App Store and isn't notarized by Apple yet, so macOS asks you to confirm the first time. Download it only from this page.
</details>

<details>
<summary><b>Does it block an app's internet?</b></summary>

Pausing freezes the whole app, so it can't use the network until you resume it. Blocking the internet while an app keeps running needs Apple's Network Extension framework, which may come in a future version.
</details>

<details>
<summary><b>Does it work on Intel Macs?</b></summary>

Not yet. The current version is built for Apple Silicon only.
</details>

## Support

Found a bug or have an idea? [Open an issue](https://github.com/moamendaif/NetWatch/issues) or email **moamendaif@gmail.com**.

---

<p align="center">
  Made by <a href="https://moamendaif.github.io"><b>Moamen Daif</b></a> · Daif Studio<br>
  <sub>© 2026 Moamen Daif. All rights reserved. NetWatch is free to download and use; its source code is not public.</sub>
</p>
