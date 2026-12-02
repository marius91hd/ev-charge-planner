# EV Charge Planner — deployment

This folder is a complete, installable web app (PWA). Once hosted online,
"Set alarm" and "Notify me" will both work properly (they only fail on
local files, not on real https:// pages).

Pick ONE of the two free options below.

---

## Option A — GitHub Pages (permanent, recommended)

1. Go to https://github.com and create a free account if you don't have one.
2. Click the "+" in the top right → "New repository".
   - Name it anything, e.g. `ev-charge-app`
   - Set it to Public
   - Click "Create repository"
3. On the new repo page, click "uploading an existing file".
4. Drag in all 5 files from this folder: `index.html`, `manifest.json`,
   `sw.js`, `icon-192.png`, `icon-512.png`.
5. Click "Commit changes".
6. Go to the repo's Settings tab → Pages (left sidebar).
7. Under "Branch", choose `main` and folder `/ (root)`, then Save.
8. Wait about a minute, then refresh — GitHub shows your live link, e.g.
   `https://yourusername.github.io/ev-charge-app/`
9. Open that link on your phone, then add it to your home screen as before
   (Chrome menu → Add to Home screen). Now alarm + notifications work fully.

---

## Option B — Netlify Drop (fastest, no account needed to start)

1. Go to https://app.netlify.com/drop
2. Drag the whole `ev-charge-app` folder onto the page.
3. Netlify gives you an instant live link, e.g.
   `https://random-name-123.netlify.app`
4. Open that link on your phone and add it to your home screen.

Note: without creating a free Netlify account, this link may expire after
some time. Sign up (free) and claim the site if you want it permanent.

---

## After hosting

- Open the live link on your phone in Chrome.
- Tap the three-dot menu → "Add to Home screen" (or "Install app" if it appears).
- Launch it from your home screen icon — it opens full-screen, works
  offline, and both the alarm and notification buttons will work as
  expected since the app is no longer running from a local file.
