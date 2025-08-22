# tic-tac-toe-GAME

# 🎮 Tic‑Tac‑Toe — 2 Players (HTML/CSS/JS)
**Author:** Ajay Ingle


A simple two‑player Tic‑Tac‑Toe that runs entirely in the browser. Enter player names, take turns (X then O), track wins across rounds, reset the board, or start a fresh match. Responsive layout and keyboard/mouse friendly.

---

## ✅ Features
- Two players with name inputs (stored in `localStorage` so they auto‑fill next time).
- Scoreboard that counts wins for X and O.
- Winning line highlight and helpful turn text.
- **Reset Board** (keep scores) and **New Match** (reset scores) controls.
- Starter alternates each round (X starts round 1, then O, then X, …).
- Responsive grid; works on mobile and desktop.
- Accessible roles/labels (`role="grid"`, `gridcell`, live turn text).

> All logic, styles, and markup live inside a single `index.html` file for easy upload.

---

## 🗂 Project structure
```
.
└── index.html   # the entire game (HTML + CSS + JS)
```

> If your file was named something else, rename it to **`index.html`** before publishing with GitHub Pages.

---

## ▶️ Run locally (no install)
- Double‑click `index.html` to open it in your browser, **or**
- If you use VS Code, right‑click `index.html` → **Open with Live Server**.

---

## ⬆️ Upload to GitHub (Web UI — zero commands)
1. Go to **github.com** → sign in.
2. Click **New** to create a repository. Example name: `tic-tac-toe-2p`.
3. Set **Public** (recommended for Pages) → **Create repository**.
4. On the repo page, click **Add file → Upload files**.
5. Drag‑and‑drop your **`index.html`** (this file) and click **Commit changes**.

### Publish with GitHub Pages (Web UI)
1. Open your repo → **Settings** → **Pages** (left sidebar).
2. Under **Build and deployment**, choose:
   - **Source**: *Deploy from a branch*
   - **Branch**: `main` (or `master`) and **/** *(root)*
3. Click **Save**. Wait 1–3 minutes.
4. Your site URL will look like:  
   `https://<your-username>.github.io/<your-repo>/`

> If you want the project to load at your root (no repo name in the URL), create a repo named **`<your-username>.github.io`** and put `index.html` in its root.

---

## ⬆️ Upload with Git (Command line)
> Use this if you’re comfortable with a terminal and have Git installed.
```bash
# 1) Create a folder and move the file into it
mkdir tic-tac-toe-2p && cd tic-tac-toe-2p
# (Copy your index.html into this folder if it isn't already)

# 2) Initialize and commit
git init
git add index.html
git commit -m "Add Tic-Tac-Toe game"

# 3) Create an empty repo on GitHub (note the HTTPS URL), then:
git branch -M main
git remote add origin https://github.com/<your-username>/<your-repo>.git
git push -u origin main
```

### Publish with GitHub Pages (CLI users still set this in the web UI)
- Repo → **Settings** → **Pages** → Source: *Deploy from a branch* → Branch: `main` / root → **Save**.

---

## 🔄 Update the site later
- **Web UI**: Upload a new `index.html` and **Commit changes**.
- **Git**: Edit locally → `git add -A` → `git commit -m "Update"` → `git push`.

GitHub Pages redeploys automatically after each push/commit to the selected branch.

---

## 🧰 Troubleshooting
- **404 or theme page instead of your game?** Ensure the file is named exactly **`index.html`** and Pages is set to the **root** of the `main` branch.
- **Still seeing the old version?** Hard refresh the page (Ctrl+F5) or clear cache; wait a minute for Pages to rebuild.
- **Private repo?** Pages may not publish unless the plan supports it. Make the repo **Public** for free use.
- **Wrong branch?** Pages must point to the branch where `index.html` lives (usually `main`).

MIT License © 2025 Ajay Ingle
## About
Built by Ajay Ingle as a simple, browser-based Tic-Tac-Toe game.




