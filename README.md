<p align="center">
  <img src="docs/icon.png" width="120" alt="Hostel Expenses Tracker icon">
</p>

<h1 align="center">Hostel Expenses Tracker</h1>

<p align="center">
  A simple, private expense tracker for students living in hostels.<br>
  Works offline, supports every currency, and exports PDF reports.
</p>

<p align="center">
  <a href="https://hostelexpenses.vercel.app"><b>Open the website</b></a> ·
  <a href="../../releases/latest"><b>Download the Android app</b></a>
</p>

---

## Screenshots

<p align="center">
  <img src="docs/screenshot-home.jpg" width="240" alt="Home screen">
  &nbsp;
  <img src="docs/screenshot-categories.jpg" width="240" alt="Custom categories">
  &nbsp;
  <img src="docs/screenshot-pdf.jpg" width="300" alt="PDF report">
</p>

## Features

- **Add expenses** with an amount, category, date and a note of up to 500 characters
- **Monthly budget:** each month has its own budget, a progress bar, and how much is left or over
- **Average spending per day** for the month
- **Category breakdown** showing where your money goes
- **Custom categories:** add your own or delete the defaults
- **Any currency:** pick from around 300 and switch anytime
- **PDF report:** export a month as a PDF and share it
- **Backup and restore:** save everything to a file and import it on another phone
- **Works offline,** with no internet needed
- **Private:** no account and no server, and your data stays on your phone
- **Dark mode,** which follows your phone's setting
- 🏆 **Hidden achievement:** there's a secret in this app. Can you find it?
- **Two versions:** a website and an Android app

## Install

**Android app (Android 10 or newer)**

1. Open the [latest release](../../releases/latest) on your phone.
2. Download `HostelExpenses.apk` and open it.
3. If Android asks, allow installing from your browser or Files app, then tap **Install**.

**Website**

Open [hostelexpenses.vercel.app](https://hostelexpenses.vercel.app). In Chrome you can tap **⋮ → Add to Home screen** to keep it like an app.

## Your data

Everything is stored on your own device. Nothing is sent to a server. Use **Export data** in the Backup card to save a backup file, and **Import data** to restore it on another phone.

## Build from source

The Android app is a small WebView wrapper around a single page, [`app/src/main/assets/index.html`](app/src/main/assets/index.html).

Requirements: JDK 17, Android SDK 34 and Gradle 8.9.

```
gradle assembleDebug
```

The APK is created at `app/build/outputs/apk/debug/app-debug.apk`. GitHub Actions builds it automatically on every push and publishes it under Releases.

## Feedback

Found a bug or have an idea? Open an issue or email [mailtast24@gmail.com](mailto:mailtast24@gmail.com?subject=Hostel%20Expenses%20Tracker%20feedback).

## License

[MIT](LICENSE) © 2026 Omio Dey

---

<p align="center">Made by <b>Omio Dey</b></p>
