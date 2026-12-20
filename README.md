# Echo

A memory game: watch the lights, repeat the pattern. Each round adds one step until you miss.

**Play it:** https://bpanait.github.io/echo/

## Play on a computer
Double-click `index.html`. Everything works except offline/install, which need a web server.

## Put it on your phone as an app
1. Open https://bpanait.github.io/echo/ on your phone (or copy this folder to any **https** web server and open that).
   - **iPhone (Safari):** Share → *Add to Home Screen*.
   - **Android (Chrome):** menu ⋮ → *Install app* (or *Add to Home screen*).
2. It opens full-screen from its icon and works offline after the first visit.

When you change any file, bump `CACHE` in `sw.js` (e.g. `echo-v6`) so phones fetch the new version.

## Files
- `index.html` – the whole game (HTML, CSS, JS)
- `manifest.webmanifest` – app name, colours, icons
- `sw.js` – offline cache
- `icons/` – app icons

## Controls
Tap the quarters. On a keyboard: `Q` `W` `A` `S`, and `Space` to start.
Tap the clock icon to see every run with its start time, length and duration; tap a run to see its sequence and where it was missed.
Your runs and top run are stored on the device. On iPhone the ring/silent switch mutes the sound.
