# Habit

A small, quiet habit tracker. One page, no accounts, no build step. Everything is stored in
`localStorage` on the device, so it works offline and survives a refresh.

**Live:** https://owaish11.github.io/habit-app/

## What it does

- Add, rename, reorder (Position arrows in the edit sheet) and delete habits.
- Target per habit: every day, or N times a week.
- One tap to tick today; open a habit to fix any earlier day in the month grid.
- Current streak and best streak per habit (days for daily habits, weeks for weekly targets).
- Month grid per habit plus this week / this month progress, and a Progress tab with per-habit and overall completion.
- Dark and light themes (toggle in the header, follows the system on first open).
- Installable PWA: manifest, maskable icons, service worker cache, in-app Install button.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | The whole app: markup, styles, logic |
| `manifest.webmanifest` | PWA metadata and icons |
| `sw.js` | Offline cache for the app shell |
| `icon-*.png` | App icons (any + maskable) |

## Notes

`sw.js` caches the shell, so after a deploy a device may show the previous version until the
service worker updates. Bump the `C` cache name in `sw.js` for a change that must land immediately.
