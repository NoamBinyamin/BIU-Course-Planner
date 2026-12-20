<div align="center">

# BIU Course Planner

**A smart timetable planner for Bar-Ilan University students**

Build, compare and optimize your semester schedule straight from the official
[BIU course catalog](https://courses.biu.ac.il/).

[![Live Demo](https://img.shields.io/badge/Live_Demo-GitHub_Pages-2ea44f?style=for-the-badge&logo=github)](https://noambinyamin.github.io/BIU-Course-Planner/)
[![Deploy](https://img.shields.io/github/actions/workflow/status/NoamBinyamin/BIU-Course-Planner/pages.yml?branch=main&style=for-the-badge&label=deploy)](https://github.com/NoamBinyamin/BIU-Course-Planner/actions/workflows/pages.yml)

![Python](https://img.shields.io/badge/Python_3-3776AB?style=flat-square&logo=python&logoColor=white)
![JavaScript](https://img.shields.io/badge/Vanilla_JS-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Playwright](https://img.shields.io/badge/Playwright-2EAD33?style=flat-square&logo=playwright&logoColor=white)
![Platform](https://img.shields.io/badge/platform-Windows-0078D6?style=flat-square&logo=windows&logoColor=white)
![UI](https://img.shields.io/badge/UI-Hebrew_(RTL)-blue?style=flat-square)

</div>

---

## Overview

BIU Course Planner turns the university's course catalog into an interactive weekly planner.
Add courses by year and semester, pick lecture and tutorial groups, keep several alternative
timetables side by side, or let the automatic builder rank every conflict-free combination
by what matters to you: fewer days on campus, fewer gaps, preferred lecturers and comfortable hours.

The app comes in two parts:

- **Local app.** A small Python server that pulls live course data from the BIU site.
- **Published copy.** A static, view-only version hosted on GitHub Pages. It works on any device and needs no setup.

> The user interface is in Hebrew (right-to-left).

## Features

### Planning
- **Live catalog data:** every lecture and tutorial group, with day, hours, lecturer, room, credits and exam dates
- **Year › semester › alternatives** hierarchy, where each semester keeps its own courses and timetables
- **Weekly calendar** with conflict detection, hover previews and personal blocked times (work, training…)
- **Drag and drop:** drag a class on the calendar to switch it to another group of the same course
- **Per-course filters** by day, lecturer and hours; reject groups; merge groups that meet at the same time

### Optimization
- **Automatic builder:** ranks every conflict-free combination by campus days, gaps and hours, and accounts for preferred or avoided lecturers
- **Side-by-side comparison** of alternatives, with automatic change summaries
- **Chosen plan** marker for each term

### Campus map
- An interactive Bar-Ilan campus map (`#map`) traced from the official university map
- Buildings used by the current plan are colored by course
- Layers you can toggle: walkways, parking, gates, food and shuttle stops

### Export and experience
- **PDF export** of the timetable or the full group catalog
- **Calendar export** (`.ics`) for Google Calendar and Outlook
- Undo and redo, notes for each alternative, a custom color for each course, and light and dark themes
- Layouts tuned for phones and tablets, including a locked view mode on phones

## Local app vs. published copy

| Capability                                          | Local app | GitHub Pages |
|-----------------------------------------------------|:---------:|:------------:|
| Add courses and fetch data from BIU                 | ✅ | ➖ |
| Refresh a course's data                             | ✅ | ➖ |
| Pick groups, alternatives, comparison, auto-builder | ✅ | ✅ |
| Blocked times, undo/redo, `.ics` export             | ✅ | ✅ |
| Campus map                                          | ✅ | ✅ |
| PDF export                                          | Direct file | Browser "Print / Save as PDF" |

The GitHub Pages copy is fully static. It has no backend, so it cannot reach the BIU site.
It shows the data last published from the local app, and it labels itself as view-only.
Changes made there are saved only in that device's browser.

## Getting started

### Prerequisites

- Windows
- [Python 3](https://www.python.org/downloads/)
- Google Chrome
- Playwright for Python:

  ```bash
  pip install playwright
  ```

### Run

```bash
git clone https://github.com/NoamBinyamin/BIU-Course-Planner.git
cd BIU-Course-Planner
start.bat
```

1. The app opens at **http://localhost:8765**.
2. A minimized Chrome window also opens. The app uses it to fetch data from the BIU site.
3. If BIU shows a captcha, that window comes to the front. Solve it once, then carry on.

## Publishing to GitHub Pages

1. In the local app, click **Publish** in the page footer. This saves all courses, alternatives
   and settings to `web/data/snapshot.json`.
2. Run `publish.bat`. It commits the snapshot and pushes it.
3. A GitHub Actions workflow deploys the `web/` folder, and the live site updates within a minute or two.

**One-time setup:** on GitHub, go to *Settings → Pages → Source* and choose **GitHub Actions**.

> [!WARNING]
> On the free GitHub plan, Pages requires a **public** repository. Anything you publish,
> including personal notes, is visible to anyone.

## Architecture

```
BIU-Course-Planner/
├── server.py                 # Local HTTP server: serves the app, fetches BIU data via
│                             # Playwright/Chrome, renders PDFs, writes the published snapshot
├── web/                      # The client app (static, framework-free)
│   ├── index.html
│   ├── app.js                # Planner, builder, calendar, comparison, campus map
│   ├── campus-data.js        # Traced campus geometry (buildings, walkways, landmarks)
│   ├── style.css
│   ├── fonts/                # Bundled Heebo font (Hebrew + Latin)
│   └── data/snapshot.json    # Published data for the GitHub Pages copy
├── start.bat                 # Launches the local app
├── publish.bat               # Commits and pushes the published snapshot
└── .github/workflows/
    └── pages.yml             # Deploys web/ to GitHub Pages on every push to main
```

**Local API** (served at `127.0.0.1:8765`)

| Endpoint            | Method | Purpose                                   |
|---------------------|--------|-------------------------------------------|
| `/api/health`       | GET    | Server status                             |
| `/api/course`       | GET    | Fetch a course's groups from the BIU catalog |
| `/api/pdf`          | POST   | Render a timetable or catalog PDF         |
| `/api/publish`      | POST   | Write `web/data/snapshot.json`            |

## Disclaimer

This is an independent student project. It is not affiliated with or endorsed by Bar-Ilan University.
Course data belongs to the university. Always confirm your final schedule in the official registration system.

## Author

**Noam Binyamin** · [GitHub](https://github.com/NoamBinyamin)
