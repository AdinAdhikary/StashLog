<div align="center">
  <img src="build/icon.png" alt="StashLog Icon" width="96" height="96" />

  <h1>StashLog</h1>

  <p><strong>Simple, private, offline-first Money In &amp; Money Out tracker.</strong></p>

  <p>
    <a href="https://github.com/AdinAdhikary/StashLog/releases/latest">
      <img src="https://img.shields.io/badge/version-v1.0.5-2ea44f?style=flat-square" alt="Version v1.0.5" />
    </a>
    <a href="https://github.com/AdinAdhikary/StashLog/releases">
      <img src="https://img.shields.io/github/downloads/AdinAdhikary/StashLog/total?style=flat-square&amp;color=0078D6" alt="Total Downloads" />
    </a>
    <img src="https://img.shields.io/badge/platform-Windows%20%7C%20macOS%20%7C%20Android%20%7C%20Linux-0078D6?style=flat-square" alt="Platform: Windows, macOS, Android, Linux" />
    <img src="https://img.shields.io/badge/storage-100%25%20local-555555?style=flat-square" alt="100% Local Storage" />
  </p>

  <p>
    <a href="https://github.com/AdinAdhikary/StashLog/releases/latest/download/StashLog-Setup.exe">Download Installer (.exe)</a> •
    <a href="https://github.com/AdinAdhikary/StashLog/releases/latest/download/StashLog.exe">Download Portable (.exe)</a> •
    <a href="https://github.com/AdinAdhikary/StashLog/releases/latest/download/StashLog-arm64.dmg">macOS (.dmg)</a> •
    <a href="https://github.com/AdinAdhikary/StashLog/releases/latest/download/StashLog-Android.apk">Android APK</a> •
    <a href="https://github.com/AdinAdhikary/StashLog/releases/latest/download/StashLog-x86_64.AppImage">Linux AppImage</a> •
    <a href="https://github.com/AdinAdhikary/StashLog/releases/latest/download/StashLog-amd64.deb">Linux .deb</a> •
    <a href="#features">Features</a> •
    <a href="#local-development">Development</a>
  </p>
</div>

---

### **_About StashLog_**

StashLog is a lightweight, offline-first personal finance tracker built for fast daily logging without accounts, cloud sync, or subscriptions. Every balance, transaction, pocket transfer, and IOU stays strictly on your device inside local storage.

---

<a id="features"></a>
### **_What's Included (Features)_**

- **Pockets & Moves:** Track balances across Cash, Mobile Wallet, and Bank, filter history by pocket, and log transfers between pockets.
- **Spending Cycles & Pace:** Start a fresh cycle on major inflows, see daily average spending, compare against the previous cycle, and estimate how many days your remaining balance will last.
- **IOUs:** Flag money lent out as an IOU and settle it back into a chosen pocket when repaid.
- **Charts & History:** Category breakdown (This Cycle / 30 Days / All Time), interactive balance-over-time chart, search, and edit/delete with Undo.
- **Privacy & Backup:** Blur toggle for amounts, local-only `localStorage` persistence, backup reminders, JSON restore, and CSV export.

---

### **_Downloads (v1.0.5)_**

All binaries are available on the [Releases](https://github.com/AdinAdhikary/StashLog/releases/tag/v1.0.5) page:

- **Windows**
  - [`StashLog-Setup.exe`](https://github.com/AdinAdhikary/StashLog/releases/latest/download/StashLog-Setup.exe) — Windows installer (NSIS, custom install directory, Start Menu & uninstaller shortcuts)
  - [`StashLog.exe`](https://github.com/AdinAdhikary/StashLog/releases/latest/download/StashLog.exe) — Windows portable build (no installation required)
- **macOS (Apple Silicon)**
  - [`StashLog-arm64.dmg`](https://github.com/AdinAdhikary/StashLog/releases/latest/download/StashLog-arm64.dmg) — macOS installer for Apple Silicon (M1 / M2 / M3 / M4)
- **Android**
  - [`StashLog-Android.apk`](https://github.com/AdinAdhikary/StashLog/releases/latest/download/StashLog-Android.apk) — Android debug build (built with Capacitor & Java 21)
- **Linux**
  - [`StashLog-x86_64.AppImage`](https://github.com/AdinAdhikary/StashLog/releases/latest/download/StashLog-x86_64.AppImage) — Linux universal/portable build
  - [`StashLog-amd64.deb`](https://github.com/AdinAdhikary/StashLog/releases/latest/download/StashLog-amd64.deb) — Linux Debian/Ubuntu package

*(Ignore `Source code (zip)` / `Source code (tar.gz)` on the release page if you just want to run the app — those are raw repository files, not binaries.)*

---

### **_Install & Security Notes_**

- **Unsigned Windows builds:** Windows SmartScreen may show a warning on first launch — click **More info → Run anyway**.
- **Unsigned macOS builds:** Because this app is not notarized with a paid Apple Developer ID, macOS may show *"StashLog is damaged and can't be opened. You should move it to the Trash."* After dragging `StashLog.app` into `/Applications`, run `xattr -cr /Applications/StashLog.app` in Terminal once, then open the app normally.
- **Android sideloading:** Enable **Install from unknown sources** if prompted when installing `StashLog-Android.apk`.
- **Linux AppImage:** Make the file executable (`chmod +x StashLog-x86_64.AppImage`) before running it, or install `StashLog-amd64.deb` on Debian/Ubuntu-based distributions with `sudo dpkg -i StashLog-amd64.deb`.

---

### **_Privacy & Data Storage_**

- **100% Local:** All data is stored locally in `localStorage` on your device. No analytics, no telemetry, no remote database, and no login required.
- **Backups:** Because data stays strictly on your device, use the built-in **JSON backup/restore** and **CSV export** features regularly—especially before reinstalling or switching devices.

---

<a id="local-development"></a>
### **_Local Development_**

```bash
npm ci
npm start

npm run build:win
npm run build:mac
npm run build:linux

npx cap sync android
cd android && ./gradlew assembleDebug
```

---

### **_Release Notes (v1.0.5)_**

**_StashLog v1.0.5 — cross-platform release of the offline-first money-in / money-out tracker across desktop (Electron) and mobile (Capacitor)._**

- Added cross-platform distribution for **Windows** (`.exe`), **macOS Apple Silicon** (`.dmg`), **Android** (`.apk`), and **Linux** (`.AppImage` and `.deb`).
- Cleaned up Android release asset naming to `StashLog-Android.apk`.
- Built macOS `arm64` binary locally on Apple Silicon while keeping Windows/Linux/Android packaging documented for repeatable builds.
- Auto-updates (`electron-updater`) are intentionally deferred to a future iteration to keep unsigned builds simple.

---

### **_Archive: Release Notes (v1.0.4)_**

**_StashLog v1.0.4 — first desktop release of the offline-first money-in / money-out tracker._**

- Included `StashLog-Setup.exe` (NSIS installer) and `StashLog.exe` (portable build).
- Preceded cross-platform macOS/Linux/Android packaging and the `StashLog-Android.apk` naming update.

**Full Changelog**: https://github.com/AdinAdhikary/StashLog/compare/v1.0.4...v1.0.5
