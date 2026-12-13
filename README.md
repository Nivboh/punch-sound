# Punch Sound

A one-tap rimshot ("ba-dum-tss") button for your punchlines, built as a web app (PWA) for iPhone and Android.

## Files

| File | Purpose |
|------|---------|
| `index.html` | The app: UI, sound, install banner |
| `manifest.json` | App name, icons and full-screen mode, used when installing on Android |
| `sw.js` | Service worker: lets Android install it as an app and lets it open offline |
| `icon.png` | Button image and home-screen icon (512×512) |
| `icon-192.png` | Smaller home-screen icon for Android |
| `icon.svg` | Source of the icon. If `icon.png` is missing, the app shows a built-in copy of it |

Live at **https://nivboh.github.io/punch-sound/**

## Install

- **iPhone:** open the link in Safari, tap Share, then **Add to Home Screen**.
- **Android:** open the link in Chrome, tap **Install now** in the banner, or the ⋮ menu → **Install app**.

Launched from the home screen, the app opens full screen and the install banner no longer appears.

## Sound on open

The app tries to play the rimshot as soon as it opens. Mobile browsers block sound until the visitor touches the page, so there it plays on the first touch anywhere on the screen.

To use your own image, replace `icon.png` with a square PNG (at least 180×180).

## Hosting

The app needs to be served over HTTPS for "Add to Home Screen" to work well, for example with GitHub Pages, Netlify or Vercel.

---
Created by **Niv Bohbut**
