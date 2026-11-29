# 🎬 CineDex — Offline-First Media & Show Tracker

**CineDex** is a fast, 100% offline-first movie and TV show tracking application inspired by TV Time. Built with a single-file **Python (FastAPI)** backend, a local **SQLite** relational database (`cinedex.db`), and a zero-dependency **HTML5/CSS3/Vanilla JS** frontend, it requires no internet connection, external CDNs, or Node.js build steps to run.

---

## ✨ Key Features

- **100% Offline Architecture:** All UI assets, deterministic procedural posters, animations, and database operations run locally without external network calls.
- **TV Time-Inspired Dark UI:** High-contrast charcoal and gold (`#FFD400`) theme featuring interactive 3D card tilt effects, smooth native Web Animations API transitions, and a cinematic video starter screen with toggleable soundtrack controls.
- **Full Relational CRUD:** Create, search, filter (Movies, TV Shows, Watchlist), update, and delete media records in real time.
- **Episode & Season Progress Tracking:** Track individual episodes across seasons with dynamic completion progress bars powered by multi-table `JOIN` queries.
- **Live SQL Monitor & Raw Console:** Every UI interaction flashes the exact SQL query executed on `cinedex.db` in a bottom dock, paired with an interactive **SQL & Tables Inspector** tab and a raw SQL console for executing custom queries on the fly.

---

## 🛠️ Tech Stack

- **Backend:** Python 3, FastAPI, Uvicorn
- **Database:** SQLite3 (`cinedex.db` with `PRAGMA foreign_keys = ON`, Views, Indexes, and Triggers)
- **Frontend:** Vanilla JavaScript (ES6+), CSS3 (Grid, Custom Properties, Backdrop Blur, 3D Transforms), HTML5 Media APIs

---

## 📁 Project Structure

```text
CineDex/
├── app.py                 # FastAPI backend, REST API endpoints, and embedded frontend UI
├── cinedex.db             # Pre-populated local SQLite relational database
├── media_assets/          # Local starter video (intro.mp4) and audio assets
├── .gitignore             # Git ignore rules
└── README.md              # Project documentation
