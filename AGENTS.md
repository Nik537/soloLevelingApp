# Solo Leveling Workout Tracker

Static HTML/CSS/JS web app — no build step, no framework, no package manager.

## Cursor Cloud specific instructions

- **No dependencies to install.** The app is pure vanilla HTML/CSS/JS with Firebase SDK loaded via CDN.
- **Dev server:** `python3 -m http.server 8000` from the repo root, then open `http://localhost:8000/public/`.
- **No lint or build steps.** There is no `package.json`, ESLint, or TypeScript.
- **Data storage:** Progress is stored in browser `localStorage`. Firebase Auth + Firestore are configured with placeholder keys and are non-functional — the app works fully without them.
