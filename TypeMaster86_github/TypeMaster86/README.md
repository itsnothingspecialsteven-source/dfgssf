# TypeMaster 86 — *we remained*

Short, replayable psychological horror for the browser. Runs as a single `index.html` — no build step, no dependencies.

## Features
- Harmless typing mask that peels away
- Multi-origin flavor (bureau / cult / alien / AI)
- Proximity pressure loop (approach toward 1.0 m)
- Disciplinary mode + strikes
- Fake crash → resume
- Secret phrases (`help`, `i want out`, `unit7`) leak redacted logs
- Hidden Operator login (tease)
- Observer Index “credits” roll
- Long-tail **Audit** that can trigger weeks later (localStorage)
- Post-credits “we remained” line minutes after closing

## Controls
- **Type** to respond, **Enter** to submit
- **Esc** = Panic (local reset; clears local profile)
- Toggle buttons: **Mute** and **Reduce flashes**

## Debug / Testing
- Append `?auditdemo` to the URL to force the Disciplinary Audit path immediately.
- Everything persists in `localStorage` under `CONF_*` keys. Use the **Panic** button or devtools to clear.

## Content notice
Photosensitivity (flashes can be reduced), intense psychological themes, simulated system behaviors (fake crash/admin), involuntary-feeling prompts, unsettling audio. No gore.

## How to run
- Double-click `index.html` or serve with any static server (e.g., `python -m http.server`).  
- **GitHub Pages**: push this folder to a repo, enable Pages → “Deploy from branch” → root. Then visit `https://<you>.github.io/<repo>/`.

## Files
- `index.html` — the whole game
- `/branding` & `/steam` — empty folders to drop your art into (see `ART_PROMPTS.md`)

## Notes
- No network calls, no system-level changes. Only `localStorage` is used.
- Audio starts on first keypress (browser policy).

## License
MIT — see `LICENSE`.
