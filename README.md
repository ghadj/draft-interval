# Draft Interval

A minimal gesture study tool for artists: load local images, set a timer, and practise drawing with full-screen focus.

**Tool** · 2026 · JavaScript · React · MIT

![The dashboard: choose an image folder, a timer mode and filters](./public/screenshots/screenshot-01.png)

*The dashboard, where you choose the images, the timer mode and the filters.*

## Overview

Gesture drawing is the practice of sketching a pose quickly, against the clock. Draft Interval shows your own reference images one after another, full screen, on a timer. It runs in the browser: images are opened from a local folder and never uploaded.

**Try it at [ghadj.github.io/draft-interval](https://ghadj.github.io/draft-interval/).**

### Features

- Load images from local folders, scanned recursively
- Anti-drift countdown timer with three modes: fixed, class sequence and memory
- Real-time filters: greyscale, flip, blur and high contrast
- Rule of thirds and line of action overlays
- Full keyboard control for hands-free practice

![Practice view with an image shown full screen and the timer running](./public/screenshots/screenshot-02.png)

*Practice view.*

## Getting started

### Use it online

Open [ghadj.github.io/draft-interval](https://ghadj.github.io/draft-interval/) and choose a folder of images.

### Run it locally

Requires Node.js (the deployment uses Node 22).

```bash
git clone https://github.com/ghadj/draft-interval.git
cd draft-interval
npm ci
npm run dev        # development server
npm run build      # production build in dist/
```

Every push to `main` is built and deployed to GitHub Pages by `.github/workflows/deploy.yml`.

## Keyboard shortcuts

| Key | Action |
|-----|--------|
| `Space` | Play/Pause |
| `←` / `→` | Previous/Next Image |
| `G` | Toggle Greyscale |
| `F` | Toggle Flip |
| `B` | Toggle Blur |
| `H` | Toggle High Contrast |
| `R` | Toggle Rule of Thirds |
| `L` | Toggle Line of Action |
| `Esc` | Exit Practice (back to Dashboard) |

## Repository structure

```
src/
  App.jsx                    switches between dashboard and practice
  components/
    Dashboard.jsx            folder, timer and filter settings
    Viewport.jsx             full-screen practice view
    Controls.jsx             on-screen controls
    overlays/                rule of thirds and line of action
  hooks/useTimer.js          anti-drift timer and its three modes
  lib/fileLoader.js          loads images from a local folder
  store/useSessionStore.js   session state (Zustand)
public/                      icons and screenshots
```

## Context

Developed in 2026 as a personal project.

## License

[MIT](LICENSE) © 2026 Georgios Hadjiantonis
