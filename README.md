# Panda Financial Tracker (Windows Desktop)

Compose Multiplatform Windows desktop app for **Panda Financial Tracker** by **Saptak Sardar (`panda4596`)**, built as part of a connected ecosystem across **Windows, Android, and Web**.

## Ecosystem Links
- **Web App:** [personal-finance-tracker-ten-neon.vercel.app](https://personal-finance-tracker-ten-neon.vercel.app/)
- **Android App:** Download directly from the [main website](https://personal-finance-tracker-ten-neon.vercel.app/)
- **Windows Desktop:** [GitHub Releases](https://github.com/panda4596/personal-finance-windows/releases)

## Features
- **Dashboard & Sync:** Balance view, income/expense tracking, quick add, and Supabase cloud sync (closing the app clears the active session)
- **Analytics & Categories:** Spending insights, custom categories, and 30-day Recently Deleted recovery
- **News, Search & Notifications:** India and global financial news, global search, and notification center
- **Desktop Experience:** Custom title bar, Snap Layouts, dark/light theme, and mascot icon
- **Background Updates:** GitHub Releases checker (`v1.0.4`, `version_code: 10400`) with Task Scheduler support (`--check-updates-headless`)

## Download & Install
1. Download the `.msi` installer from [Releases](https://github.com/panda4596/personal-finance-windows/releases) or [personal-finance-tracker-ten-neon.vercel.app](https://personal-finance-tracker-ten-neon.vercel.app/).
2. **Not Digitally Signed Yet:** This build is not signed with a code-signing certificate yet. If Windows SmartScreen or UAC warns you, click **More info -> Run anyway** (or **Yes** on UAC).
3. Optionally register the background update task (runs at logon and every 12 hours when online):

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File ".\app\desktopApp\installer\register-panda-update-task.ps1" -AppExePath "$env:LOCALAPPDATA\Panda Financial Tracker\Panda Financial Tracker.exe"
```

## Availability & Roadmap
- **Region:** Currently available for **India** (INR) only. Support for more countries and currencies is planned for future updates.
- **Languages:** Currently available in English. Multi-language support will be added in future updates.
- **Future Plans:** Expanding the Panda ecosystem across Windows, Android, and Web with improved sync, alerts, and customization.

## License
- **License:** Apache License 2.0
- Please refer to the `LICENSE` file in this repository for full license terms and conditions.

## Support & Contact
- **Website Contact Page:** [saptak-dev.vercel.app/contacts](https://saptak-dev.vercel.app/contacts)
- **Bug Reports & Feature Requests:** [GitHub Issues](https://github.com/panda4596/personal-finance-windows/issues)
- **Developer:** Saptak Sardar (`panda4596`)
