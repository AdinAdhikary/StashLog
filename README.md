# StashLog

**StashLog** is a private, offline-first **Money In & Money Out** desktop and web tracker built for people with irregular income, multiple pockets, and informal IOUs. It runs on an Electron desktop shell (`main.js` + `electron-builder`) backed by a single-file web application (`index.html`), a Web App Manifest (`manifest.json`), and a service worker (`sw.js`)[cite: 3, 4, 5, 7, 8]. All balances, categories, notes, and settings stay local in `localStorage`—no accounts, no cloud sync, and no backend server[cite: 8].

> **Downloading for Windows?** Go straight to **[Releases](https://github.com/0hStealth/stashlog/releases/latest)** and grab **`StashLog-Setup.exe`** (installer) or **`StashLog.exe`** (portable)[cite: 5]. Do **not** download **Source code (zip)** or **tar.gz** expecting prebuilt binaries.

---

## Table of Contents

- [Why StashLog Exists](#why-stashlog-exists)
- [Downloads & Installation](#downloads--installation)
  - [Windows (Installer & Portable)](#windows-installer--portable)
  - [macOS & Linux](#macos--linux)
  - [Mobile (PWA & Future Native Track)](#mobile-pwa--future-native-track)
- [Features & How They Work](#features--how-they-work)
  - [Multi-Pocket Balances & Transfers](#multi-pocket-balances--transfers)
  - [Spending Cycles, Daily Pace & Runway](#spending-cycles-daily-pace--runway)
  - [IOUs & Paybacks](#ious--paybacks)
  - [Category Breakdown & Balance Curve](#category-breakdown--balance-curve)
  - [History, Search, Filters & Undo](#history-search-filters--undo)
  - [Privacy Mode, Currencies & Backups](#privacy-mode-currencies--backups)
  - [Quick-Repeat Entries & URL Shortcuts](#quick-repeat-entries--url-shortcuts)
- [Data Model & Storage](#data-model--storage)
- [Project Structure](#project-structure)
- [Local Development & Building](#local-development--building)
- [GitHub Releases & CI/CD](#github-releases--cicd)
- [Troubleshooting & Known Caveats](#troubleshooting--known-caveats)
- [Roadmap](#roadmap)

---

## Why StashLog Exists

Traditional budgeting apps assume fixed monthly paychecks, bank API connections, and a single balance number. In real life, money arrives in chunks (multi-month allowances, freelance payouts, gifts, refunds), sits split across physical cash, mobile wallets, and bank accounts, and temporarily leaves as loans to friends.

StashLog focuses on four practical questions:
1. **How much do I actually have right now—and in which pocket?**[cite: 8]
2. **How fast am I burning through this cycle compared to the last one?**[cite: 8]
3. **How many days will my remaining money last at this pace?**[cite: 8]
4. **Who still owes me money?**[cite: 8]

---

## Downloads & Installation

### Windows (Installer & Portable)

From **[GitHub Releases](https://github.com/0hStealth/stashlog/releases/latest)**:

- **`StashLog-Setup.exe`** — NSIS installer (`oneClick: false`, `allowToChangeInstallationDirectory: true`). Lets you pick the installation directory and creates Start Menu/uninstaller entries[cite: 5].
- **`StashLog.exe`** — Portable Electron build. Runs directly without installing.

**SmartScreen note:** Because the Windows binaries are currently built without a paid code-signing certificate, Windows Defender SmartScreen may block first launch. Click **More info → Run anyway**.

### macOS & Linux

Manual Windows uploads in Releases do not include macOS or Linux binaries. Cross-platform desktop builds are designed to run via GitHub Actions on `v*` tags (see [GitHub Releases & CI/CD](#github-releases--cicd)).

### Mobile (PWA & Future Native Track)

Electron only targets desktop OSes—it cannot compile into an Android APK/AAB or iOS IPA. When hosted over HTTPS (for example, GitHub Pages, Cloudflare Pages, or Netlify), StashLog ships with PWA support[cite: 4, 7, 8]:

- **Android (Chrome):** Open the `⋮` menu → **Install app** or **Add to Home screen**[cite: 8].
- **iPhone / iPad (Safari):** Tap **Share (⬆️)** → **Add to Home Screen**[cite: 8].

---

## Features & How They Work

### Multi-Pocket Balances & Transfers

StashLog computes live balances across three pockets from your transaction ledger:
- **Cash** (`💵`)
- **Mobile Wallet** (`📱`)
- **Bank** (`🏦`)

Moving funds between pockets (for example, an ATM withdrawal from Bank to Cash) is recorded as a `transfer` entry so your total net balance stays unchanged while each pocket updates accurately[cite: 8]. Clicking any pocket pill in the hero card filters the history list to transactions touching that pocket[cite: 8].

### Spending Cycles, Daily Pace & Runway

- **Cycle starts:** Inflows marked as starting a cycle define the active cycle window (with multi-pocket inflows on the same start date grouped into the cycle pool)[cite: 8].
- **Progress bar:** Shows the percentage of the current cycle remaining and color-shifts as runway tightens[cite: 8].
- **Summary cards:**
  - **Last Big Money In:** Amount, date/age, and label of the active cycle[cite: 8].
  - **Daily Spending Average:** Cycle spend divided by elapsed days, plus an approximate 30-day projection and previous-cycle comparison when available[cite: 8].
  - **Will Last About:** Estimated days and approximate months remaining at your current daily spend rate[cite: 8].

### IOUs & Paybacks

- **Flagging an IOU:** When logging Money Out (or selecting **Lent / IOU**), mark the entry as an IOU so it leaves your pocket immediately without inflating your spending totals[cite: 8].
- **Settling:** The **People Owe You** card lists open IOUs and lets you mark them **Got Paid Back**, depositing the payback into a chosen pocket and linking it to the original loan[cite: 8].

### Category Breakdown & Balance Curve

- **Where Money Went:** Stacked bar and clickable category list scoped to **This Cycle**, **30 Days**, or **All Time** (excluding open/unsettled IOUs from spend totals). Clicking a category cross-filters the history list[cite: 8].
- **Money Left Over Time:** Interactive SVG balance curve with hover/touch scrubbing and a zero-baseline dashed reference[cite: 8].

### History, Search, Filters & Undo

- Grouped by day with daily In/Out summaries[cite: 8].
- Filter by **All**, **Money Out**, **Money In**, **Moves**, **IOUs**, or **This Cycle**, plus free-text search across notes, categories, and dates[cite: 8].
- Every entry can be edited or deleted; deletions expose a 5-second **Undo** toast (and revert linked IOU payback states)[cite: 8].

### Privacy Mode, Currencies & Backups

- **Privacy blur:** Toggle the eye/blur button in the top bar to blur sensitive amounts across the UI[cite: 8].
- **Currencies:** Switch between `৳` (BDT), `$` (USD), `€` (EUR), `£` (GBP), and `₹` (INR)[cite: 8]. Defaults to `৳` for `Asia/Dhaka` time zones and `$` otherwise[cite: 8].
- **Backups & reminders:** After 12 non-demo edits since the last backup, StashLog surfaces a reminder dot and banner[cite: 8]. Supports:
  - **JSON backup & restore** (`.json` array of transactions)[cite: 8]
  - **CSV export** (`.csv` spreadsheet with Date, Type, Pocket, Category, Amount, Note, and IOU status)[cite: 8]
  - **Example/demo data** and **Reset & Start Fresh**[cite: 8]

### Quick-Repeat Entries & URL Shortcuts

- **Quick Repeat:** When logging Money Out, StashLog surfaces up to 4 frequent/recent expenses as one-tap chips[cite: 8].
- **Action query params & manifest shortcuts:** Opening `./index.html?action=out`, `?action=in`, or `?action=transfer` opens the corresponding entry modal immediately (also wired in `manifest.json` shortcuts)[cite: 4, 8].

---

## Data Model & Storage

`index.html` stores state in browser `localStorage` under two keys[cite: 8]:

- `StashLog_v3_data`: `{ initialized, transactions, isDemo, changesSinceBackup, lastBackupAt, backupReminderDismissedAt }`[cite: 8]
- `StashLog_v3_settings`: `{ currency, privacyMode }`[cite: 8]

Transaction records use one of three shapes[cite: 8]:
- **Inflow / Outflow:** `id`, `type` (`"in"` | `"out"`), `amount`, `pocket` (`"cash"` | `"mobile"` | `"bank"`), `category`, `note`, `date` (`YYYY-MM-DD`), optional `isCycleStart`, `isIOU`, `iouSettled`, `isIOUPayback`, `linkedIouId`[cite: 8]
- **Transfer:** `id`, `type: "transfer"`, `amount`, `fromPocket`, `toPocket`, `note`, `date`[cite: 8]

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
├── package.json        # Electron & electron-builder Windows config
├── package-lock.json   # Locked npm dependency tree
└── .gitignore          # Ignores node_modules/, dist/, stashlog-dist*, .DS_Store
