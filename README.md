# Daily Triage

A lightweight, local-first daily capture and task triage web app built with zero external dependencies. Designed for IST datewise planning, Top-3 priority enforcement, automatic rollover tracking, and 11:00 PM PARA handoff digests.

**Live App:** [https://designzkreativ.github.io/daily-triage/](https://designzkreativ.github.io/daily-triage/)

---

## Key Features

- **Top-3 Daily Priority Cap:** Enforces focus by limiting active daily priorities to three high-leverage items.
- **PARA Category Routing:** Routes tasks directly into `Capture Inbox`, `Quick Batch (<10m)`, `YouTube`, `WordPress`, `MBA 2027`, and `Personal/Errands`.
- **IST Datewise Logs & Automatic Rollover:** Tracks tasks by Indian Standard Time (`Asia/Kolkata`), rolls over unfinished items automatically, and highlights stale tasks carried forward for 3+ days.
- **Cross-Date Search & Date Switcher:** Inspect past logs or search across historical entries directly in the browser.
- **Local-First Backup & Portability:** Stores state in `localStorage` with one-click JSON export/import and a 7-day backup reminder badge—no cloud account or database required.
- **11:00 PM IST Digest Export:** Formats active and completed items into a structured daily digest ready for Second Brain synchronization.

---

## Architecture & Principles

- **Zero Dependencies:** Pure semantic HTML5, modern CSS, and vanilla ES6+ JavaScript (`index.html` / static assets). No build step, bundler, or third-party runtime.
- **Offline-Ready:** Runs directly in any modern desktop or mobile browser and hosts cleanly on GitHub Pages.
- **Data Ownership:** All task data remains in local browser storage unless explicitly exported via JSON.

---

## Local Usage

1. Clone or download this repository:
   ```bash
   git clone [https://github.com/designzkreativ/daily-triage.git](https://github.com/designzkreativ/daily-triage.git)
