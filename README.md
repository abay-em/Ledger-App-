# Ledger

A journal, task, and project-log app I built for myself. I wanted one place to dump daily notes, track todos, and keep a running log of what I'm building (versions, features, bugs) without juggling five different apps. Started as a plain HTML page, then got wrapped into an Android app.

[![Download Latest APK](https://img.shields.io/github/v/release/abay-em/Ledger-App-?label=Download%20Latest%20APK&style=for-the-badge&color=e08a8a)](https://github.com/abay-em/Ledger-App-/releases/latest/download/Ledger.apk)
[![All Releases](https://img.shields.io/badge/All%20Releases-GitHub-181717?style=for-the-badge&logo=github)](https://github.com/abay-em/Ledger-App-/releases/latest)

## Screenshots

| Journal (Dark · Rose) | Tasks & Reminders (Dark · Rose) | Notebooks (Light · Sage) |
| :---: | :---: | :---: |
| <img src="docs/screenshots/journal.png" alt="Ledger Journal View" width="250" /> | <img src="docs/screenshots/tasks.png" alt="Ledger Tasks View" width="250" /> | <img src="docs/screenshots/notebooks.png" alt="Ledger Notebooks View" width="250" /> |

## Features

- **Journal**: Dead simple, no clutter. Just write, tag your mood, and attach photos.
- **Tasks**: Todo list with due dates, countdown bars, recurring schedules, and local reminders.
- **Notebooks**: Keep notes with diagrams, flowcharts, and tables, log project versions/features/bugs as you go, and export any of it straight to PDF.
- **Backup & Restore**: Export everything to a JSON file and restore from it later. Auto-backs up every 3 days.
- **Themes**: Dark and light mode with five accent colors (`rose`, `amber`, `sage`, `sky`, `lavender`).

## Install

### Android (APK)

1. **[Download Ledger.apk (latest)](https://github.com/abay-em/Ledger-App-/releases/latest/download/Ledger.apk)** from [Releases](https://github.com/abay-em/Ledger-App-/releases/latest).
2. Open the downloaded `Ledger.apk` on your phone.
3. If Android asks, allow **Install unknown apps** for your browser or file manager, then tap **Install**.

### Web

Open [`www/index.html`](www/index.html) in any browser. No build step needed.

### Build from Source

1. Open the `android/` folder in Android Studio.
2. Let Gradle sync.
3. Go to **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
4. The APK will be in `android/app/build/outputs/apk/`.

## Tech Stack

- HTML / CSS / JavaScript (`www/index.html`)
- Capacitor / Android WebView (`android/`)

## License

MIT. See [LICENSE](LICENSE) for details.
