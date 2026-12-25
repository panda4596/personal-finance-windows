# Panda Financial Tracker (Windows Desktop)

Compose Multiplatform Windows desktop application for **Panda Financial Tracker** by **panda4596**, built to pair with the Android and web ecosystem while keeping offline-first local storage and Supabase cloud sync.

## Features
- **Dashboard & Transactions:** Balance overview, income/expense tracking, quick add screen, and local cache + cloud sync
- **Analytics & Categories:** Filterable spending analytics, custom categories, and 30-day Recently Deleted recovery
- **News, Search & Notifications:** Financial news feed, global search with synced history, and notification center
- **Windows Desktop Chrome:** Custom title bar, Snap Layouts, dark/light theme support, and mascot window icon
- **Zero-Power Background Updates:** GitHub Releases updater (`DesktopGitHubReleaseChecker`) paired with a Task Scheduler headless check (`--check-updates-headless`)

## Download & Install
1. Grab the latest `.msi` installer from the [Releases](https://github.com/panda4596/personal-finance-windows/releases) page.
2. Run the installer. If Windows SmartScreen or UAC shows an unknown publisher prompt, select **More info → Run anyway**.
3. Register the background update task in PowerShell (runs on logon and every 12 hours only when network is available, with no 24/7 polling):

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File ".\app\desktopApp\installer\register-panda-update-task.ps1" -AppExePath "$env:LOCALAPPDATA\Panda Financial Tracker\Panda Financial Tracker.exe"
