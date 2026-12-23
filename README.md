[README.md](https://github.com/user-attachments/files/36760172/README.md)

<div align="center">

# 📋 Daily Triage — Personal Task & Digest Hub

**A zero-dependency single-file web app for daily task triage, backed by a single rolling JSON master file and automated 7:30 PM IST Google Drive sync.**

![Platform](https://img.shields.io/badge/Platform-Windows%2011-0078D6?style=for-the-badge&logo=windows11&logoColor=white)
![Web App](https://img.shields.io/badge/App-Single--File%20HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![Sync](https://img.shields.io/badge/Cloud%20Sync-rclone%20%2B%20Task%20Scheduler-F5A623?style=for-the-badge&logo=googledrive&logoColor=white)
![Hosting](https://img.shields.io/badge/Hosted-GitHub%20Pages-222222?style=for-the-badge&logo=github&logoColor=white)
![License](https://img.shields.io/badge/Repo-Code%20%26%20Docs%20Only-6E7681?style=for-the-badge&logo=github&logoColor=white)

[Features](#-key-features) • [Architecture](#-architecture--sync-flow) • [Automation Schedule](#-automation-quick-reference) • [Usage Guide](#-usage-guide) • [Security](#-security--privacy)

</div>

---

## ✨ Key Features

| Module | What It Does |
| :--- | :--- |
| **🖥️ Zero-Dependency Web App (`index.html`)** | Plain HTML5/CSS/vanilla JS hosted live at `designzkreativ.github.io/daily-triage/` with no build step, npm, or external frameworks. |
| **📄 Single Rolling Master JSON** | Exports and updates a single `daily-triage-master.json` file on the `D:` drive rather than cluttering storage with multiple dated JSON files. |
| **📝 Daily Markdown Digests** | Generates dated digest snapshots (`daily-triage-digest-YYYY-MM-DD.md`) alongside the master JSON for quick review. |
| **☁️ Automated Google Drive Sync** | `Sync-DailyTriage.ps1` pushes the master JSON and daily digest to `gdrive:Second Brain/DailyTriage` via `rclone`. |
| **⏰ Unattended Task Scheduler Run** | `DailyTriage_730PM_Sync` runs daily at 7:30 PM IST with power and catch-up settings enabled so missed runs complete when the PC wakes. |

---

## 🏗️ Architecture & Sync Flow

```mermaid
flowchart LR
    subgraph Local["💻 Windows 11 (D:\\Projects\\DailyTriage\\)"]
        direction TB
        UI["🌐 index.html\n(Daily Triage App)"]
        JSON[("📄 daily-triage-master.json\n(Single Rolling File)")]
        MD["📝 daily-triage-digest-YYYY-MM-DD.md\n(Daily Digest)"]
        PS["⚡ Sync-DailyTriage.ps1\n(Task Scheduler Trigger)"]
    end

    subgraph Cloud["☁️ Google Drive (rclone)"]
        GDRIVE["📂 gdrive:Second Brain/DailyTriage"]
    end

    GH["🐙 GitHub Pages\ndesignzkreativ/daily-triage\n(Code & Docs Only)"]

    UI --> JSON
    UI --> MD
    JSON --> PS
    MD --> PS
    PS -->|"rclone sync / copy"| GDRIVE
    UI -.->|"Manual git push main"| GH
```

---

## ⏰ Automation Quick Reference

| Component | Path / Name | Schedule / Behavior |
| :--- | :--- | :--- |
| **Scheduled Task** | `DailyTriage_730PM_Sync` | Daily at **7:30 PM IST** (power & catch-up enabled) |
| **Sync Script** | `Sync-DailyTriage.ps1` | Syncs `daily-triage-master.json` and daily `.md` digest to Google Drive |
| **Cloud Destination** | `gdrive:Second Brain/DailyTriage` | Stores master JSON and dated digest snapshots |
| **Live URL** | `https://designzkreativ.github.io/daily-triage/` | Served directly from `main` branch via GitHub Pages |

---

## 🌐 Usage Guide

1. **Open the App:** Visit `https://designzkreativ.github.io/daily-triage/` or open the local `index.html` in `D:\Projects\DailyTriage\`.
2. **Triage & Update:** Add, prioritize, and complete daily items directly in the browser.
3. **Export Master JSON:** Save updates back to `daily-triage-master.json` on the `D:` drive (replaces the same file each time).
4. **Automatic Cloud Backup:** At **7:30 PM IST**, `DailyTriage_730PM_Sync` pushes the updated JSON and digest to `gdrive:Second Brain/DailyTriage`.
5. **Deploy App Changes:** Run `git push origin main` from `D:\Projects\DailyTriage\` when updating `index.html` or `README.md`.

---

## 🔒 Security & Privacy

> **Zero Personal Data on GitHub:** `.gitignore` excludes all local sync scripts, master JSON files, and daily Markdown digests.

- **Never commit** `daily-triage-master.json`, `daily-triage-digest-*.md`, or local sync logs.
- Only static application files (`index.html`, `README.md`, `.gitignore`) are tracked in Git.

---

<div align="center">

**Maintained for Windows 11 · Automated Daily Schedule: Every Day @ 7:30 PM IST**

</div>
