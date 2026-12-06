# Raid & Ruin

Old-school raid-builder. One file: `index.html` (canvas game, no build step, no dependencies).

## Play
- **PC:** double-click `play.bat` (or open `index.html` in Edge/Chrome).
- **iPhone:** open the hosted URL in Safari, Share -> Add to Home Screen.

## Saves
The village lives in the browser's `localStorage` (key `raidruin_v1`), plus a `_prev` backup of the last session.
Settings has **Export save** / **Import save** (a `.json` file) to move a village between devices.
Storage is per browser, per origin, so Safari and the Home Screen app do NOT share a save.
See `docs/saves.md`.
