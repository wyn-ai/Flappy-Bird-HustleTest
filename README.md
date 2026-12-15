# Skyline Dash by Proptiply™

A mobile-first, touch-friendly Flappy Bird-style game set in a warm city skyline. Installable as a Progressive Web App (works offline).

- Tap / click / Space to flap
- Easy, Normal and Hard modes
- Coins, plus shield, slow-mo, coin-magnet and double-points power-ups
- Six unlockable skins, sound and music, saved high scores

## Project layout

| File | Purpose |
| --- | --- |
| `index.html` | The whole game (HTML, CSS and JS in one file) |
| `manifest.webmanifest` | PWA manifest (name, colors, icons) |
| `sw.js` | Service worker: offline app shell. Bump `VERSION` when you change cached files |
| `icons/` | App icon (SVG source plus 192, 512, maskable, Apple touch and favicon PNGs) |
| `vercel.json` | Headers and clean URLs for Vercel |

## Run locally

No build step. Any static server works (a service worker needs `http://localhost` or HTTPS, not `file://`):

```bash
npx serve .
```

## Deploy to Vercel

1. Import this repo at https://vercel.com/new.
2. Framework preset: **Other**. Leave build command and output directory empty (the repo root is served as-is).
3. Deploy. Every push to `main` redeploys.

Or from the CLI: `npx vercel --prod`.

## Install as an app

- **Android / Chrome / Edge:** use the in-game "Install app" button or the browser's install prompt.
- **iPhone / iPad (Safari):** Share, then **Add to Home Screen**.

## Class links

The game-over screen promotes the Co-Living and RAP classes. Set the two URLs in `CLASS_LINKS` near the top of the script in `index.html` to make the cards tappable links.
