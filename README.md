<div align="center">

  <img src="build/icon.ico" alt="StashLog Logo" width="140" />

  <h1>StashLog</h1>

  <p>
    <strong>Simple, private, offline-first Money In &amp; Money Out tracker.</strong>
  </p>

  <p>
    <a href="https://github.com/AdinAdhikary/StashLog/releases/latest">
      <img src="https://img.shields.io/github/v/release/AdinAdhikary/StashLog?style=flat-square&amp;label=version&amp;color=2ea44f" alt="Latest Version" />
    </a>
    <a href="https://github.com/AdinAdhikary/StashLog/releases">
      <img src="https://img.shields.io/github/downloads/AdinAdhikary/StashLog/total?style=flat-square&amp;label=downloads&amp;color=0969da" alt="Total Downloads" />
    </a>
    <img src="https://img.shields.io/badge/platform-Windows%20%7C%20Linux%20%7C%20Android-0078D6?style=flat-square" alt="Platform: Windows, Linux, Android" />
    <img src="https://img.shields.io/badge/storage-100%25%20local-555555?style=flat-square" alt="100% Local Storage" />
  </p>

  <p>
    <a href="https://github.com/AdinAdhikary/StashLog/releases/latest/download/StashLog-Setup.exe">Download Installer (.exe)</a> •
    <a href="https://github.com/AdinAdhikary/StashLog/releases/latest/download/StashLog.exe">Download Portable (.exe)</a> •
    <a href="https://github.com/AdinAdhikary/StashLog/releases/latest/download/StashLog-x86_64.AppImage">Linux AppImage</a> •
    <a href="https://github.com/AdinAdhikary/StashLog/releases/latest/download/StashLog-amd64.deb">Linux .deb</a> •
    <a href="https://github.com/AdinAdhikary/StashLog/releases/latest/download/StashLog%20Android%20APK.apk">Android APK</a> •
    <a href="#features">Features</a> •
    <a href="#local-development">Development</a>
  </p>

</div>

---

### **_Release Notes (v1.0.5)_**

**_StashLog v1.0.5 — cross-platform release of the offline-first money-in / money-out tracker across desktop (Electron) and mobile (Capacitor)._**

### **_Downloads_**

- **`StashLog-Setup.exe`** — Windows installer (NSIS, custom install directory, Start Menu &amp; uninstaller shortcuts)
- **`StashLog.exe`** — Windows portable build (no installation required, run directly from any folder or USB drive)
- **`StashLog-x86_64.AppImage`** — Linux portable/universal build (attach from the `linux-installers` workflow artifact on run `51355275530` if not yet listed under Assets)
- **`StashLog-amd64.deb`** — Linux Debian/Ubuntu package (attach from the `linux-installers` workflow artifact on run `51355275530` if not yet listed under Assets)
- **`StashLog Android APK.apk`** — Android debug build (replaces the earlier `app-debug.apk` filename)
- **macOS (`.dmg` / `.zip`):** Temporarily delayed — GitHub-hosted `macos-latest` (arm64) runners failed to acquire a runner (`Internal server error` / capacity constraints) after multiple retries; builds will be attached once the hosted runner pool stabilizes.

*(Ignore `Source code (zip)` / `tar.gz` if you just want the app — those are raw repository snapshots, not prebuilt binaries.)*

---

<a id="features"></a>
### **_What's Included_**

- **Pockets &amp; Moves**
  - Track separate balances across **Cash**, **Mobile Wallet**, and **Bank**.
  - Filter transaction history by pocket so you can audit individual accounts without mixing totals.
  - Log transfers between pockets while keeping net worth accurate.
- **Spending Cycles &amp; Pace**
  - Start a fresh cycle on major inflows (salary, stipends, payouts, or lump sums).
  - Track daily average spending and compare burn rate against the previous cycle.
  - Estimate how many days your remaining balance will last at your current pace.
- **IOUs**
  - Flag money lent out as an IOU so receivables stay visible instead of looking like permanent expenses.
  - Settle IOUs back into a chosen pocket when repaid.
- **Charts &amp; History**
  - Category breakdowns across **This Cycle**, **30 Days**, and **All Time**.
  - Interactive balance-over-time chart for spotting spikes and trends.
  - Full search, filtering, and edit/delete workflows with **Undo**.
- **Privacy &amp; Backup**
  - Blur toggle to hide amounts on shared screens or in public.
  - Local-only `localStorage` persistence with zero mandatory cloud accounts.
  - Backup reminders, JSON restore, and CSV export for spreadsheets.

---

### **_Install &amp; Security Notes_**

- **Unsigned Windows builds:** Windows SmartScreen may show a warning on first launch — click **More info → Run anyway**.
- **Linux packaging &amp; CI:** Linux binaries were built with a `1024x1024` `build/icon.png` and maintainer metadata in `package.json`. Where `electron-builder` skipped auto-publishing against an existing `v1.0.5` release entry (`existingType=release publishingType=draft`), attach the extracted `.AppImage` and `.deb` files manually via **Edit release**.
- **macOS recovery:** Re-run only `desktop (macos-latest)` from the `v1.0.5` workflow once GitHub's arm64 runner pool recovers, then attach `.dmg` and `.zip` if auto-publish is skipped.
- **Android sideloading:** Enable install from unknown sources if prompted when sideloading `StashLog Android APK.apk`.

---

<a id="local-development"></a>
### **_Local Development_**

npm ci
npm start

npm run build:win
npm run build:mac
npm run build:linux

npx cap sync android
cd android && ./gradlew assembleDebug

---

### **_Archive: Release Notes (v1.0.4)_**

**_StashLog v1.0.4 — first desktop release of the offline-first money-in / money-out tracker._**

- Included `StashLog-Setup.exe` (NSIS installer) and `StashLog.exe` (portable build).
- Preceded cross-platform Linux/Android CI packaging and the `StashLog Android APK.apk` naming update.

**Full Changelog**: https://github.com/AdinAdhikary/StashLog/compare/v1.0.4...v1.0.5

