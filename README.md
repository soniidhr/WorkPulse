# WorkPulse

**WorkPulse** is a lightweight Windows time tracker that lives in your system tray. Punch in when you start, punch out when you leave — it handles everything else automatically.

---

## Features

- 🟢 **System tray** — green/red icon shows punch status at a glance
- ⏱ **Auto punch** — punches IN on startup, OUT on exit
- 🔒 **Lock/sleep aware** — punches OUT on screen lock or sleep, IN on wake
- 📊 **Live dashboard** — web UI at `localhost:5000` with today's stats, break tracking, and progress bar
- 📅 **Calendar view** — monthly grid coloured by hours worked
- 📈 **Analytics** — weekly/monthly charts, avg start/end time, day-of-week breakdown
- 🏢 **Portal sync** — pulls attendance from your HRMS portal automatically each morning
- 🔔 **Overtime alerts** — tray notification when daily target is reached
- ⬇ **Auto-update** — checks for new versions on startup, installs with one click
- 📤 **CSV export** — export punch records for any date range

---

## Download

Go to the [**Releases**](../../releases/latest) page and download the installer.

---

## Installation

1. Run `PunchMonitor-Setup-x.x.x.exe`
2. Accept the UAC prompt — needed to install a trusted certificate
3. Follow the installer steps
4. WorkPulse starts automatically and appears in the system tray

> **First run only:** Windows may show a SmartScreen warning on the installer itself. Click **More info → Run anyway**. Once installed, the app EXE is signed and trusted on your machine.

---

## Usage

| Action | How |
|---|---|
| Open dashboard | Double-click tray icon |
| Manual punch IN/OUT | Right-click tray icon |
| Check for updates | Right-click → Check for Updates |
| Exit | Right-click → Exit |

Dashboard tabs:

- **Today** — live punch log, break budget, sync status
- **Analytics** — weekly/monthly charts and stats
- **Calendar** — month view with day details
- **Settings** — target hours, alerts, portal sync, port

---

## System Requirements

- Windows 10 or later (x64)
- No installation of .NET or Node required — fully self-contained
