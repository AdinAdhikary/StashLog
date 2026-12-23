<div align="center">

  <img src="build/icon.png" alt="StashLog Logo" width="140" />

  <h1>StashLog</h1>

  <p>
    <strong>Simple, private, offline-first Money In & Money Out tracker.</strong>
  </p>

  <p>
    <a href="https://github.com/AdinAdhikary/StashLog/releases/latest">
      <img src="https://img.shields.io/github/v/release/AdinAdhikary/StashLog?style=flat-square&label=version&color=2ea44f" alt="Latest Version" />
    </a>
    <a href="https://github.com/AdinAdhikary/StashLog/releases">
      <img src="https://img.shields.io/github/downloads/AdinAdhikary/StashLog/total?style=flat-square&label=downloads&color=0969da" alt="Total Downloads" />
    </a>
    <img src="https://img.shields.io/badge/platform-Windows-0078D6?style=flat-square" alt="Platform: Windows" />
    <img src="https://img.shields.io/badge/storage-100%25%20local-555555?style=flat-square" alt="100% Local Storage" />
  </p>

  <p>
    <a href="https://github.com/AdinAdhikary/StashLog/releases/latest/download/StashLog-Setup.exe">Download Installer (.exe)</a> •
    <a href="https://github.com/AdinAdhikary/StashLog/releases/latest/download/StashLog.exe">Download Portable (.exe)</a> •
    <a href="#features">Features</a> •
    <a href="#local-development">Development</a>
  </p>

</div>

---

## Overview

**StashLog** is a private, offline-first **Money In & Money Out** desktop and web tracker built for people with irregular income, multiple pockets, and informal IOUs. It runs inside an Electron desktop shell (`main.js` + `electron-builder`) backed by a single-file web application (`index.html`), a Web App Manifest (`manifest.json`), and a service worker (`sw.js`). All balances, categories, notes, and settings stay local in `localStorage`—no accounts, no cloud sync, and no backend server.

> **Downloading for Windows?** Use the direct links above or go to **[Releases](https://github.com/AdinAdhikary/StashLog/releases/latest)** and grab **`StashLog-Setup.exe`** (installer) or **`StashLog.exe`** (portable). Do **not** download **Source code (zip)** or **tar.gz** expecting prebuilt binaries.

---

## Downloads & Installation

### Windows (Installer & Portable)

- **`StashLog-Setup.exe`** — NSIS installer (`oneClick: false`, `allowToChangeInstallationDirectory: true`). Lets you choose the installation directory and creates Start Menu and uninstaller shortcuts.
- **`StashLog.exe`** — Portable Electron build. Opens directly with no installation step.

**SmartScreen note:** Because the Windows binaries are currently unsigned, Windows Defender SmartScreen may show a warning on first launch. Click **More info → Run anyway**.

### macOS & Linux

Manual Windows uploads do not include macOS or Linux binaries. Automated cross-platform desktop builds are configured via GitHub Actions on `v*` tags (see [GitHub Releases & CI/CD](#github-releases--cicd)).

### Mobile (PWA)

Electron only targets desktop operating systems and cannot compile into an Android APK/AAB or iOS IPA. When hosted over HTTPS (for example, GitHub Pages, Cloudflare Pages, or Netlify), StashLog works as an installable Progressive Web App:

- **Android (Chrome):** Open the `⋮` menu → **Install app** or **Add to Home screen**.
- **iPhone / iPad (Safari):** Tap **Share (⬆️)** → **Add to Home Screen**.

---

## Features

### Multi-Pocket Balances & Transfers
Live balances across three pockets computed straight from your ledger:
- **Cash** (`💵`)
- **Mobile Wallet** (`📱`)
- **Bank** (`🏦`)

Moving funds between pockets (for example, an ATM withdrawal from Bank to Cash) is recorded as a `transfer` entry so your net total stays accurate while each pocket updates cleanly. Click any pocket pill in the hero card to filter history to that pocket.

### Spending Cycles, Daily Pace & Runway
- **Cycle starts:** Inflows marked as starting a cycle define the active spending window (multi-pocket inflows on the same start date are grouped into the cycle pool).
- **Progress bar:** Tracks the percentage of the current cycle remaining and color-shifts as runway tightens.
- **Summary cards:** Displays **Last Big Money In**, **Daily Spending Average** (with ~30-day projection and previous-cycle comparison), and **Will Last About** (estimated days/months remaining at your current pace).

### IOUs & Paybacks
- Flag any outflow as an **IOU** so it leaves your pocket immediately without inflating spending totals.
- Settle loans inside the **People Owe You** card by clicking **Got Paid Back**, depositing the repayment into a chosen pocket and linking it to the original entry.

### Category Breakdown & Balance Curve
- **Where Money Went:** Stacked bar and clickable category breakdown scoped to **This Cycle**, **30 Days**, or **All Time** (unsettled IOUs excluded). Click any category to cross-filter history.
- **Money Left Over Time:** Interactive SVG balance curve with hover/touch scrubbing and a dashed zero-baseline reference.

### History, Search, Filters & Undo
- Daily grouped ledger with In/Out summaries.
- Filter by **All**, **Money Out**, **Money In**, **Moves**, **IOUs**, or **This Cycle**, plus free-text search across notes, categories, and dates.
- Edit or delete any entry; deletions expose a 5-second **Undo** toast that also reverts linked IOU payback states.

### Privacy Mode, Currencies & Backups
- **Privacy blur:** Toggle the eye/blur button in the top bar to hide sensitive amounts across the screen.
- **Currencies:** Switch between `৳` (BDT), `$` (USD), `€` (EUR), `£` (GBP), and `₹` (INR). Defaults to `৳` for `Asia/Dhaka` and `$` otherwise.
- **Backups & reminders:** Surfaces a reminder dot/banner after 12 non-demo edits since your last backup. Supports **JSON backup & restore**, **CSV export**, **Example/demo data**, and **Reset & Start Fresh**.

### Quick-Repeat & Shortcuts
- **Quick Repeat:** Up to 4 frequent/recent expenses surface as one-tap chips when logging Money Out.
- **Action URLs:** Opening `./index.html?action=out`, `?action=in`, or `?action=transfer` launches the matching modal immediately (wired into `manifest.json` shortcuts).

---

## Data Model & Storage

State is persisted in `localStorage` under two keys:
- `StashLog_v3_data`: `{ initialized, transactions, isDemo, changesSinceBackup, lastBackupAt, backupReminderDismissedAt }`
- `StashLog_v3_settings`: `{ currency, privacyMode }`

Transaction records follow one of three shapes:
- **Inflow / Outflow:** `id`, `type` (`"in"` | `"out"`), `amount`, `pocket` (`"cash"` | `"mobile"` | `"bank"`), `category`, `note`, `date` (`YYYY-MM-DD`), optional `isCycleStart`, `isIOU`, `iouSettled`, `isIOUPayback`, `linkedIouId`
- **Transfer:** `id`, `type: "transfer"`, `amount`, `fromPocket`, `toPocket`, `note`, `date`

---

## Project Structure

```text
stashlog/
├── build/
│   ├── icon.ico
│   ├── installerIcon.ico
│   └── uninstallerIcon.ico
├── index.html          # Full UI, styles, charts, state & localStorage logic
├── main.js             # Electron main process (BrowserWindow, external link handling)
├── manifest.json       # PWA manifest, SVG icons, and quick-action shortcuts
├── sw.js               # Cache-first asset / network-first HTML service worker
├── package.json        # Electron & electron-builder configuration
├── package-lock.json   # Locked npm dependency tree
└── .gitignore          # Ignores node_modules/, dist/, stashlog-dist*, .DS_Store
