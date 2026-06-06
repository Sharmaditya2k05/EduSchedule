# EduSchedule — Timetable Management System

A full-featured, browser-based Timetable Management System with role-based access for Admins, Faculty, and Students.

> **No installation required.** Just open `index.html` in any modern browser — or host it on GitHub Pages with one click.

---

## Live Demo

> If hosted on GitHub Pages: `https://<your-username>.github.io/<repo-name>/`

---

## Features

### Admin
- Dashboard with workload stats and today's classes
- View timetable for any batch (B1–B14)
- View consolidated timetable per faculty member
- Add, cancel, reschedule, and change rooms for classes
- Room conflict detection with alternative suggestions
- Faculty double-booking prevention
- Staff management (add/edit/remove Admin & Faculty, assign batches)
- Student management (add/remove, search, filter by batch)
- Reports: Faculty workload, room utilization, conflict checker

### Faculty
- Personal timetable across all assigned batches
- Cancel or reschedule own classes with validation

### Student
- Visual weekly timetable grid for their batch

---

## Demo Credentials

| Role    | Username | Password |
|---------|----------|----------|
| Admin   | `admin`  | `admin123` |
| Faculty | `rpatel` | `pass1`  |
| Faculty | `sverma` | `pass2`  |
| Student | `E23001` | `s1`     |
| Student | `E23002` | `s2`     |

---

## Getting Started

### Option 1 — Open Locally
```bash
# Just open the file in your browser
open index.html
# or double-click it in your file explorer
```

### Option 2 — GitHub Pages (recommended)
1. Push this repo to GitHub
2. Go to **Settings → Pages**
3. Set source to `main` branch, `/ (root)`
4. Your app will be live at `https://<username>.github.io/<repo>/`

---

## Project Structure

```
timetable-management-system/
├── index.html       # Complete app (frontend + in-memory backend)
└── README.md
```

Everything is contained in a single `index.html` file — no build tools, no dependencies, no server needed.

---

## Data Model

Mirrors the original Java project structure:

| Entity | Details |
|--------|---------|
| **Batches** | B1 through B14 |
| **Time Slots** | 09:00–10:00, 10:00–11:00, 11:00–12:00, 12:00–13:00, 14:00–15:00, 15:00–16:00 |
| **Days** | Monday–Saturday |
| **Rooms** | G1–G9 (Ground), FF1–FF9 (First Floor), TS1–TS9 (Top Storey) |
| **Subjects** | Data Structures, OOP, Discrete Mathematics, Physics, Chemistry, DBMS, OS, CN, Digital Logic, Microprocessors, Software Engineering, Mathematics-II |

> **Note:** All data is stored in-memory. Changes reset on page reload. To persist data, extend the JS to use `localStorage` or connect to a backend API.

---

## Tech Stack

- **Pure HTML/CSS/JavaScript** — zero dependencies
- **Google Fonts** — DM Sans + DM Mono
- CSS custom properties for theming
- Responsive layout (sidebar collapses on mobile)

---

## Original Java Project

This web app is a full reimplementation of a Java console application with the following classes:
`User`, `Student`, `TimetableEntry`, `TimetableManager`, `FileManager`, `Main`

The business logic (conflict detection, role-based access, batch assignment) is faithfully ported from the original Java source.

---

## License

MIT — free to use, modify, and distribute.
