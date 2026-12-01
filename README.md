# SpineGuard

A personal iPhone web app (PWA) for a 10-minute daily mobility & core stability routine: long torso, tight calves/posterior chain, guarded lower back.

- Guided timer with interval cues, chimes and a finish jingle; per-step Start buttons
- Daily checklist, streak, sensitive-day (regression) mode
- Back-feel rating (0–10), notes, 5-week calendar and 30-day trend
- Data is stored only on the device (localStorage); export/import backup in the About tab

No build step: it's plain `index.html` + `sw.js` + `manifest.json`.

Run locally: `python3 -m http.server 8765`, then open http://localhost:8765.

On iPhone: open the hosted URL in Safari → Share → Add to Home Screen. Always launch from that icon so progress stays in one place.

When you change files, bump `VERSION` in `sw.js` so the installed app picks up the update.
