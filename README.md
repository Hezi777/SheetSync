<p align="center">
  <img src="src/sheetsync/ui/app_icon.png" width="128" alt="SheetSync logo">
</p>

<h1 align="center">SheetSync</h1>

<p align="center">
  Keep local Excel workbooks and Google Sheets in sync, in both directions.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/platform-Windows-0078D6?style=for-the-badge" alt="platform: Windows">
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/React-61DAFB?style=for-the-badge&logo=react&logoColor=black" alt="React">
  <img src="https://img.shields.io/github/v/release/Hezi777/SheetSync?style=for-the-badge&label=release" alt="Latest release">
  <img src="https://img.shields.io/github/license/Hezi777/SheetSync?style=for-the-badge" alt="MIT license">
</p>

<p align="center">
  <a href="https://github.com/Hezi777/SheetSync/releases/latest">Download for Windows</a> ·
  <a href="#set-up-google-access">Set up Google access</a> ·
  <a href="docs/development.md">Development</a>
</p>

![The SheetSync dashboard with sync pairs, their status and recent activity](docs/screenshots/dashboard.png)

SheetSync is for people who work in Excel but need a reliable copy in Google Sheets. It watches your `.xlsx` files, merges changes from both sides, and writes the result back.

There is no server and no shared account. You bring your own Google credentials, and they stay on your PC.

## Features

- **Two-way merge.** Both sides can change between syncs. Conflicts follow the rule you pick, and every one is logged.
- **Automatic or on demand.** Sync when a file is saved, when the sheet changes, on a timer, or by hand.
- **Per-pair control.** Choose the direction, map column names, and pause or pin each pair.
- **Works offline.** Attempts are queued and retried once you reconnect.
- **Stays out of the way.** Runs in the system tray, with optional notifications.
- **Full history** you can export as CSV.

## Install

Download the installer from the [latest release](https://github.com/Hezi777/SheetSync/releases/latest) and run it. It needs Windows 10 or later and no admin rights.

### Set up Google access

An API key isn't enough for private spreadsheets, so SheetSync signs in with OAuth. You do this once:

1. In the [Google Cloud Console](https://console.cloud.google.com), create or select a project.
2. Enable the **Google Sheets API** and the **Google Drive API**.
3. Go to **APIs & Services > Credentials** and create an **OAuth Client ID** of type **Desktop app**.
4. Download the JSON file.
5. Open SheetSync, choose that file, and sign in with Google.

## Troubleshooting

| Message | Fix |
|---|---|
| `Choose your own Google OAuth Desktop client JSON before signing in` | Restart onboarding and choose the JSON file |
| `Google account is not connected` | Connect Google from onboarding or Settings |
| `Excel file not found` | Update the path in Settings |
| `Waiting for Excel to release file` | Nothing to do. SheetSync retries by itself |
| `Match column 'ID' is missing` | Add the column to both header rows, or switch to row-position matching |
| `Offline` | The attempt is queued and retried on the next sync |

## Run from source

You need Windows 10 or later, Python 3.11 or later, and Node.js 18 or later.

```powershell
git clone https://github.com/Hezi777/SheetSync.git
cd SheetSync
python -m venv .venv
.\.venv\Scripts\pip install -r requirements.txt
npm install
npm run build
.\.venv\Scripts\python src\sheetsync_desktop.py
```

[Development](docs/development.md) covers the project structure, local data files and release builds.

## Tech stack

| Layer | Technology |
|---|---|
| Desktop shell | PyWebView |
| Backend | Python 3.11 or later |
| File watching | watchdog |
| Excel and Sheets | openpyxl, gspread |
| Interface | React, Vite |
| Tray and alerts | pystray, plyer |
| Packaging | PyInstaller, Inno Setup |

## Privacy

Credentials and tokens are stored only on your PC, and spreadsheet data goes only to Google's APIs. You can revoke access at any time in your [Google Account settings](https://myaccount.google.com/permissions).

## License

[MIT](LICENSE)
