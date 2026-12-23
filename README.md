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
