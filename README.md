# Dashboard — PWA install guide

This folder is a complete, installable web app. It needs to be **hosted somewhere with a
URL** (installing a PWA from local files directly doesn't work on phones) — the easiest free
option is Netlify.

## 1. Host it (2 minutes, no account tricks needed)

1. Go to **https://app.netlify.com/drop** on your computer.
2. Drag this whole folder (`index.html`, `manifest.json`, `service-worker.js`,
   `icon-192.png`, `icon-512.png`) into the drop zone.
3. Netlify gives you a live URL like `https://your-app-name.netlify.app`.

(Vercel, GitHub Pages, or Cloudflare Pages all work the same way if you prefer one of those.)

## 2. Install it on your phone

**Android (Chrome):**
1. Open the Netlify URL in Chrome.
2. Tap the **⋮** menu → **Add to Home screen** → **Install**.
3. It now behaves like a native app: its own icon, opens full-screen, no browser bar.

**iPhone (Safari):**
1. Open the URL in Safari (must be Safari, not Chrome, for this to work on iOS).
2. Tap the **Share** icon → **Add to Home Screen** → **Add**.

## What makes it a "real" PWA

- `manifest.json` tells the OS the app's name, icon, and that it should open in
  standalone (full-screen, no address bar) mode.
- `service-worker.js` caches the app shell so it opens instantly and keeps working
  offline after the first load.
- All your data (tasks, notes, habits, budget) is saved in the phone's local storage —
  it stays on your device and persists between sessions.

## Notes

- If you ever want to reset all data, clear the site's storage from your phone's
  browser/app settings.
- The app currently loads React and the fonts from a CDN on first run — after that,
  the service worker keeps the core app shell cached for fast, offline access.
