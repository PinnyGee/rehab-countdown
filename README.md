# Rehab Countdown

A private, installable countdown app (PWA) for Pinny's stay at **Lexington Center for Recovery, Inc.**, 3rd Floor, Garnet Health Medical Center, Harris, NY.

Live at [rehab.gtecus.com](https://rehab.gtecus.com). On iPhone, open it in Safari and use **Share → Add to Home Screen**.

## Dates

- **Entered:** Tuesday, December 15, 2026
- **60-Day Hope:** Saturday, February 13, 2027 (possible early exit)
- **90-Day Full Program:** Monday, March 15, 2027 (full stay)

All day counts use local calendar dates, so they stay correct across the March daylight-saving change.

## Features

- **Hey Pinny** greeting with a live clock and date
- **Day X of 90** progress ring and a 90-tile progress grid (tap any tile to see its date)
- Countdown cards for the 60-day and 90-day targets
- Milestone badges for days 7, 14, 30, 45, 60 and 90
- A daily quote near the top, drawn from 398 positive quotes with author credits, plus a button for another one
- Celebration banner and confetti when the 60-day or 90-day target is reached
- Private daily mood check-in (1–5), check-in streak, and a journal with add/edit/delete — stored only in the browser on your device, with JSON export/import backup
- Shareable progress card image (iOS share sheet, or download)
- Live daily schedule for Lexington Center for Recovery with day tabs, a Now / Up Next strip, and past items checked off
- Weather for Harris, NY with a 5-day forecast (Open-Meteo), cached for offline use
- Live clock and date
- Compact layout on iPhone and a two-column dashboard on TV and desktop screens
- Themes: Calm Teal (default), Warm Sunrise, and Soft Light
- Works offline; updates load automatically when online (network-first service worker)

## Files

- `index.html` — the whole app (HTML, CSS, JS)
- `manifest.json` — PWA manifest
- `service-worker.js` — offline cache (`rehab-countdown-v3`)
- `icons/` — app icons and the Lexington Center for Recovery logo
- `CNAME` — custom domain `rehab.gtecus.com`
