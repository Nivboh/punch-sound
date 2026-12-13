# Punch Sound

A one-tap rimshot ("ba-dum-tss") button for your punchlines, built as a single-file web app (PWA) for iPhone and mobile.

## Files

| File | Purpose |
|------|---------|
| `index.html` | The whole app: UI, sound, install banner, inline web-app manifest |
| `icon.png` | Button image and iOS home-screen icon (512×512) |
| `icon.svg` | Source of the icon. If `icon.png` is missing, the app shows a built-in copy of it |

## Install on iPhone

1. Open the hosted `index.html` in Safari.
2. Tap the Share button, then **Add to Home Screen**.
3. Launch it from the home screen. It opens full screen and the install banner no longer appears.

To use your own image, replace `icon.png` with a square PNG (at least 180×180).

## Hosting

The app needs to be served over HTTPS for "Add to Home Screen" to work well, for example with GitHub Pages, Netlify or Vercel.

---
Created by **Niv Bohbut**
