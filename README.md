<h1 align="center">
  <img src="assets/icon.png" alt="" width="128"><br>
  NetWatch
</h1>

<p align="center"><b>Live network speed and the apps using it, right next to your clock. For Mac and Windows.</b></p>

<p align="center">
  <img src="assets/tour/00-brand.gif" alt="The NetWatch icon drawing itself: a shield, a Wi-Fi signal and a pulse line" width="100%">
</p>

<p align="center">
  <a href="https://github.com/moamendaif/NetWatch/releases/latest"><img src="https://img.shields.io/github/v/release/moamendaif/NetWatch?label=version&color=8A4DFF" alt="Latest version"></a>
  <img src="https://img.shields.io/badge/macOS-13%2B%20·%20Apple%20Silicon-3D5CFF" alt="macOS 13 or later, Apple Silicon">
  <img src="https://img.shields.io/badge/Windows-11%20·%2064--bit-3D5CFF" alt="Windows 11, 64-bit">
  <img src="https://img.shields.io/badge/price-free-35E08A" alt="Free">
  <a href="https://github.com/moamendaif/NetWatch/releases"><img src="https://img.shields.io/github/downloads/moamendaif/NetWatch/total?color=FF3B5C" alt="Downloads"></a>
</p>

<p align="center">
  <a href="https://github.com/moamendaif/NetWatch/releases/latest/download/NetWatch.dmg"><b>⬇&nbsp; Download for Mac</b></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/moamendaif/NetWatch/releases/latest/download/NetWatch-Setup.exe"><b>⬇&nbsp; Download for Windows</b></a>
  &nbsp;·&nbsp;
  <a href="#install">How to install</a>
  &nbsp;·&nbsp;
  <a href="https://moamendaif.github.io/apps/netwatch/">Website</a>
</p>

---

**NetWatch** shows your live upload and download speed next to the clock, and exactly which apps are using the network. Pause or quit any app in one click, and see how much data you use each day, month and year. No account, no ads, no tracking.

## Features

| | |
|---|---|
| **Live speed next to the clock** | In the Mac menu bar or on the Windows taskbar. Upload in red, download in blue, with a *Meter*, *Bars* or *Wave* graph, or just the numbers. |
| **Quick look** | One click on Mac, or hover on Windows: speeds, the last 2 minutes and the top 3 apps. |
| **Everything in one window** | Double-click the speeds to see every app on the network, your usage history and settings. |
| **Per-app traffic** | See which apps are using the internet right now, how fast, and how much they used today. |
| **One-click control** | ⏸ Pause, ▶ resume or ✕ quit any app straight from the list. |
| **Usage history** | Day, month and year views, a calendar of busy days and the top apps. |
| **Protected system parts** | Parts of macOS and Windows can't be paused by mistake. |
| **MB/s or Mbps** | Show speeds in bytes, or in bits like internet plans and speed tests. |
| **Light, dark or auto** | Follows your computer, or pick one. |
| **Updates by itself** | New versions install quietly. Every update is signed and checked first. |

## A closer look

<p align="center"><img src="assets/tour/01-hero.png" alt="NetWatch: live network speed, right next to your clock" width="100%"><img src="assets/tour/02-menubar.png" alt="The speeds in the Mac menu bar and the quick-look panel" width="100%"><img src="assets/tour/03-apps.png" alt="Every app on the network, with pause, resume and quit" width="100%"><img src="assets/tour/04-live.gif" alt="A close-up of the live meter filling up as traffic grows" width="100%"><img src="assets/tour/05-usage.gif" alt="Usage history by day, month and year, with a calendar of busy days" width="100%"><img src="assets/tour/06-windows.png" alt="NetWatch on Windows 11: the taskbar, the quick panel and the main window" width="100%"><img src="assets/tour/07-windows-live.gif" alt="On Windows: hover the taskbar for a quick look, double-click to open everything" width="100%"><img src="assets/tour/08-features.gif" alt="Light and dark side by side, MB/s or Mbps, and more features" width="100%"></p>

<sub>Screens use sample data.</sub>

<p align="center"><img src="assets/tour/09-closing.png" alt="One app for Mac and Windows. Download it free on GitHub, and support it if you like it." width="100%"></p>

## Install

### Mac

1. Download **[NetWatch.dmg](https://github.com/moamendaif/NetWatch/releases/latest/download/NetWatch.dmg)** (about 5 MB) and open it.
2. Double-click **Install NetWatch.pkg**.

#### The first time you open it: “Apple could not verify…”

NetWatch is free and doesn’t come from the App Store, so its installer isn’t notarized by Apple. The first time you open it, macOS shows a message such as **“Install NetWatch.pkg” Not Opened** or **“Install NetWatch.pkg” can’t be opened because Apple cannot check it for malicious software**. This is expected. You allow it once, and macOS remembers your choice.

1. In that message, click **Done** (or **OK**). Don’t click **Move to Trash**.
2. Open the **Apple menu → System Settings → Privacy & Security**.
3. Scroll down to **Security**. You’ll see **“Install NetWatch.pkg” was blocked to protect your Mac** (or *was blocked from use because it is not from an identified developer*). Click **Open Anyway**.
   The button only appears for about an hour after you try to open the installer. If you don’t see it, double-click **Install NetWatch.pkg** again, then come back here.
4. Enter your Mac password or use Touch ID when asked.
5. One more message appears. Click **Open Anyway** (or **Open**). The installer starts.

> **On macOS 14 Sonoma** there's a shortcut: Control-click (or right-click) **Install NetWatch.pkg**, choose **Open**, then click **Open** in the message. macOS 15 Sequoia removed this shortcut, so use the steps above there.

#### Finish installing

1. In the installer, click **Continue**, then **Install**.
2. Approve once with Touch ID, Apple Watch or your password, then click **Close**.
3. NetWatch opens by itself in the menu bar, next to the clock. Click the speeds for a quick look, or double-click them to see everything. You can eject the NetWatch disk image now.

<details>
<summary><b>What if macOS says the installer “is damaged and can’t be opened”?</b></summary>

When you download from this page, this message usually comes from the download tag that macOS adds to the file, not from a broken file. To clear the tag:

1. Eject the **NetWatch** disk image if it’s open (click ⏏ next to it in Finder).
2. Open **Terminal**: press <kbd>⌘</kbd> + <kbd>Space</kbd>, type **Terminal** and press **Return**.
3. Type `xattr -d com.apple.quarantine ` (with a space at the end), drag **NetWatch.dmg** from your Downloads folder into the Terminal window, and press **Return**. The line looks like this:
   ```sh
   xattr -d com.apple.quarantine ~/Downloads/NetWatch.dmg
   ```
4. Close Terminal, open **NetWatch.dmg** again and double-click **Install NetWatch.pkg**. If the “Apple could not verify” message appears, follow the steps above.

If macOS says the file **contains malware**, don’t open it. Move it to the Trash and report the problem.
</details>

> **Requirements:** a Mac with Apple Silicon (M1 or later) running macOS 13 Ventura or later.

### Windows

1. Download **[NetWatch-Setup.exe](https://github.com/moamendaif/NetWatch/releases/latest/download/NetWatch-Setup.exe)** (about 50 MB).
2. **If your browser warns about the download.** The installer is new and isn’t signed with a paid certificate, so the browser may hold it back:
   - **Microsoft Edge** says it *isn’t commonly downloaded*. Point to the download, click **…** (More actions) and choose **Keep**. If you see **Show more**, click it, then **Keep anyway**.
   - **Google Chrome** says it’s *suspicious* or *may be dangerous*. In the downloads list, click **Keep** or **Download suspicious file**.
3. Open the downloaded **.exe** file.
4. **If Windows shows “Windows protected your PC”.** This blue window from Microsoft Defender SmartScreen appears for new apps and has only a **Don’t run** button at first. Click **More info**, check that the app name matches, then click **Run anyway**.
5. **When Windows asks “Do you want to allow this app to make changes to your device?”**, click **Yes**. NetWatch needs admin rights to see the traffic of each app. It installs right away.
6. Leave **Open NetWatch** ticked and click **Finish**.
7. NetWatch starts on the taskbar, next to the clock, and from now on starts with Windows. Hover over the speeds for a quick look, or double-click them to see everything.

<details>
<summary><b>What if Windows says “Smart App Control blocked an app” or “Part of this app has been blocked”?</b></summary>

Smart App Control is a Windows 11 security feature that blocks every app without a paid signature, and it has no **Run anyway** button. The only way to install is to turn it off: open **Start → Windows Security → App & browser control → Smart App Control settings** and choose **Off**, then run the installer again. On some Windows versions you can’t turn Smart App Control back on without resetting Windows, so decide whether that suits you first.
</details>

If Windows Security or your antivirus reports a **threat**, stop and [open an issue](https://github.com/moamendaif/NetWatch/issues).

> **Requirements:** Windows 11, 64-bit (x64). Windows 10 may work, but hasn't been tested yet.

## Updates

NetWatch updates itself. It checks this page shortly after it starts and every 6 hours, downloads the new version, checks its signature and installs it quietly. Anything that isn't signed by the developer is refused. You'll see one short line saying it was updated.

To check right away, open NetWatch, go to **Settings** and click **Check now**. Your settings and usage history are kept.

## Privacy and security

- **Your usage stays on your computer.** Which apps you use and how much data you use are saved only on your computer:
  - Mac: `~/Library/Application Support/NetWatch`, readable by your user alone.
  - Windows: `%LOCALAPPDATA%\NetWatch`.
- **NetWatch only goes online for two things:**
  - **Updates:** it reads the latest version from this GitHub page.
  - **Feedback you choose to send:** your message, your email if you add it, and basic system facts (app version, OS version, computer model, memory, screen size, language and NetWatch settings). It never sends your IP address, Wi‑Fi name, files, or which apps you use.
- **No analytics, no ads, no account.**
- **What the installer adds:**
  - Mac: `/Applications/NetWatch.app` and `/Library/PrivilegedHelperTools/netwatch-helper`, a small helper that lets NetWatch pause apps with a system-level part and install updates, without asking for your password every time. It only pauses, resumes or quits apps in `/Applications`, and refuses macOS itself and security tools. Every action is logged: open the **Console** app and search for `netwatch`.
  - Windows: `C:\Program Files\NetWatch` and a sign-in task called **NetWatch** that starts it with admin rights, which Windows needs to show the traffic of each app.
- **No freezing left behind:** quitting NetWatch resumes every app it paused, even after a crash.

## Uninstall

### Mac

1. Double-click the speeds in the menu bar, go to **Settings** and click **Remove** next to the admin helper (asks for your password once).
2. Click **Quit NetWatch**.
3. Move `/Applications/NetWatch.app` to the Trash.
4. Optional: delete `~/Library/Application Support/NetWatch` to erase your usage history.

### Windows

1. Open **Settings → Apps → Installed apps**, find **NetWatch** and click **Uninstall**.
2. Optional: delete `%LOCALAPPDATA%\NetWatch` to erase your usage history.

## FAQ

<details>
<summary><b>Why does my computer warn me when I open it?</b></summary>

NetWatch isn't signed by Apple or Microsoft yet, so macOS and Windows ask you to confirm the first time. Download it only from this page.
</details>

<details>
<summary><b>Does it block an app's internet?</b></summary>

Pausing freezes the whole app, so it can't use the network until you resume it. Blocking the internet while an app keeps running may come in a future version.
</details>

<details>
<summary><b>Does it work on Intel Macs?</b></summary>

Not yet. The Mac version is built for Apple Silicon only.
</details>

## Feedback and support

Found a bug or have an idea? Click **Feedback** inside NetWatch, [open an issue](https://github.com/moamendaif/NetWatch/issues) or email **moamendaif@gmail.com**.

NetWatch is free. If it helps you, you can [support my work](https://moamendaif.github.io/support/).

---

<p align="center">
  Made by <a href="https://moamendaif.github.io"><b>Moamen Daif</b></a> · Daif Studio<br>
  <sub>© 2026 Moamen Daif. All rights reserved. NetWatch is free to download and use; its source code is not public.</sub>
</p>
