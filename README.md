# Ledger

A journal + task + project-log app I built for myself — somewhere to dump daily notes, track todos, and keep a running log of what I'm building (versions, features, bugs) without juggling five different apps. Started as a plain HTML page, ended up wrapped into an Android app.

[![Download Latest Release](https://img.shields.io/github/v/release/abay-em/Ledger-App-?label=Download%20Latest%20APK&style=for-the-badge&color=e08a8a)](https://github.com/abay-em/Ledger-App-/releases/latest/download/Ledger.apk)
[![GitHub Releases](https://img.shields.io/badge/All%20Releases-GitHub-181717?style=for-the-badge&logo=github)](https://github.com/abay-em/Ledger-App-/releases/latest)

---

## Screenshots

| Journal (Dark · Rose) | Tasks & Reminders (Dark · Rose) | Notebooks (Light · Sage) |
| :---: | :---: | :---: |
| <img src="docs/screenshots/journal.png" alt="Ledger Journal View" width="250" /> | <img src="docs/screenshots/tasks.png" alt="Ledger Tasks View" width="250" /> | <img src="docs/screenshots/notebooks.png" alt="Ledger Notebooks View" width="250" /> |

---

## Features

- **Journal** — Dead simple, no clutter. Just write, tag your mood, and attach photos.
- **Tasks** — Todo list with due dates, countdown bars, recurring schedules, and local reminders so you actually stay on top of things.
- **Notebooks** — Keep structured notes with diagrams, flowcharts, and tables, log project versions/features/bugs as you go, and export any of it straight to PDF.
- **Backup & Restore** — Export everything to a JSON file, restore from it later, with automatic backups every 3 days.
- **Themes & Accents** — Dark/light theme with five accent colors (`rose`, `amber`, `sage`, `sky`, `lavender`).

---

## Install

### Android (Recommended — 1-Click APK)

1. **[Download Latest Release (`Ledger.apk`)](https://github.com/abay-em/Ledger-App-/releases/latest/download/Ledger.apk)** (or browse [All Releases](https://github.com/abay-em/Ledger-App-/releases/latest)).
2. Open the downloaded `Ledger.apk` on your Android device.
3. If prompted, allow **Install unknown apps** for your browser or file manager, then tap **Install**.

### Run the Web App Directly

No build step required — just open [`www/index.html`](www/index.html) in any modern browser.

### Build the Android APK Yourself

1. Open the `android/` folder in Android Studio.
2. Let Gradle sync.
3. Go to **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
4. The APK will be output to `android/app/build/outputs/apk/`.

---

## Tech Stack

- **HTML / CSS / JavaScript** — Offline-first core app logic (`www/index.html`)
- **Capacitor / Android WebView** — Native Android packaging & local notifications (`android/`)

---

## License

MIT — see [LICENSE](LICENSE) for details.
