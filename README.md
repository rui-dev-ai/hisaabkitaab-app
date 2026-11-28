# HisaabKitaab AI — Download page

**Hisaab bhi, hifazat bhi.** The download website for the HisaabKitaab AI Android app, by Team Hawk AI (NUTECH Islamabad) for the CYE 2026 Hackathon Innovation Sprint.

Live site: `https://<your-github-username>.github.io/hisaabkitaab-app/`

## What is in this repo

| Path | What it is |
|---|---|
| `index.html` | The website |
| `assets/css/style.css` | Styles |
| `assets/js/main.js` | Small scripts: QR code, slideshow, scroll animations, settings at the top |
| `assets/img/` | Logo and app screenshots |
| `assets/video/demo.mp4` | The 2-minute demo video |
| `apk/` | **Put `HisaabKitaab-AI.apk` here** |

## Updating the app

1. Build a new APK.
2. Replace `apk/HisaabKitaab-AI.apk` with the new file (same name).
3. Change `APP_VERSION` in `assets/js/main.js`.
4. Commit and push. GitHub Pages updates in about a minute.

## Built with

- Plain HTML, CSS and JavaScript (no framework)
- [Inter](https://fonts.google.com/specimen/Inter) font from Google Fonts
- [goQR.me QR code API](https://goqr.me/api/) for the download QR code
- Hosted on GitHub Pages
