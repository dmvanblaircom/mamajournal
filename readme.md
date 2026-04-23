# 🌸 Mama's Journal — Twin Pregnancy Tracker PWA

A beautiful Progressive Web App for tracking pregnancy symptoms and generating OB reports.

## Features

- **This Week** — Week-by-week twin milestones (weeks 4–38), baby size comparisons, due date calculator, and what to watch for
- **Log Symptoms** — One-tap logging for 10 common pregnancy symptoms with severity and optional notes
- **Relief Tips** — 6 evidence-based tips per symptom, expanded on tap
- **OB Report** — Formatted symptom frequency report with notes, shareable via Web Share API or clipboard copy

## Installing (iOS)

1. Open `index.html` in Safari
2. Tap the **Share** button (box with arrow)
3. Tap **"Add to Home Screen"**
4. Tap **Add** — the app appears on your home screen like a native app

## Installing (Android)

1. Open in Chrome
2. Tap the ⋮ menu → **"Add to Home Screen"** or **"Install App"**
3. Confirm — it installs like a native app

## Hosting Options (required for installation)

The app must be served over HTTPS to be installable as a PWA. Free options:

- **Netlify Drop** — drag the folder to [drop.netlify.com](https://drop.netlify.com) → instant HTTPS URL
- **Vercel** — `npx vercel` in this folder → instant deployment
- **GitHub Pages** — push to a repo, enable Pages in settings

## Files

```
mamas-journal/
├── index.html      ← Main app (React + Babel, runs in browser)
├── manifest.json   ← PWA manifest (name, icons, colors)
├── sw.js           ← Service worker (offline caching)
├── icon-192.png    ← App icon (home screen)
├── icon-512.png    ← App icon (splash screen)
└── README.md       ← This file
```

## Data Storage

All symptom logs are stored in the browser's localStorage — they stay on the device and are never sent anywhere.

---

Built with love for a twin mama 🌸
