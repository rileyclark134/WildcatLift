# Wildcat Lift

Workout planner, rest timer and lift progress charts. Installs to a phone home screen as an app.

## Files
| File | What it does |
|---|---|
| index.html | The app |
| manifest.json | App name, icon and full-screen setting |
| icon-180.png | iPhone home-screen icon |
| icon-192.png, icon-512.png | Android icons |
| sw.js | Lets the app open offline |
| icon.svg | Source artwork for the icons (optional) |

## Put it online with GitHub Pages
1. github.com → **+ → New repository** → name it `lift-log` → **Public** → Create.
2. Click **uploading an existing file**, drag in every file in this folder, **Commit changes**.
3. **Settings → Pages** → Source: Deploy from a branch → Branch: `main`, folder `/ (root)` → Save.
4. Wait 1–2 minutes. Your link: `https://YOUR-USERNAME.github.io/lift-log/`

## Install on a phone
- iPhone (Safari): Share → **Add to Home Screen**
- Android (Chrome): ⋮ → **Install app**

## Moving your existing workouts over
The new site stores data separately from the old link. On the old version: Exercises tab → **Copy backup**.
In the installed app: Exercises tab → paste into the box → **Restore from pasted text**. Do this once per profile.

## Updating later
Upload the changed `index.html` to the repo, and raise the version number on the CACHE line in `sw.js` (v3 → v4) and upload that too.
