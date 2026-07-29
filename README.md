# SafeSea — Real Working App (PWA)

This is a real, installable mobile app — not a static mockup. It uses your
phone's actual GPS and a real live backend, so the fisherman's phone and the
family's phone genuinely stay in sync.

## What's real here
- **Real GPS**: uses your phone's location (`navigator.geolocation`) and
  checks it against the actual 1974 India–Sri Lanka IMBL coordinates for the
  Palk Strait.
- **Real live backend**: Firebase Realtime Database (free tier) syncs the
  boat's state, alerts, and SOS between devices in real time.
- **Installable**: has a manifest + service worker, so it can be added to a
  phone's home screen and opens like a normal app, with basic offline support.

## 1. Connect a free backend (5 minutes, no credit card)
1. Go to https://console.firebase.google.com and create a new project (free
   "Spark" plan).
2. In the left menu: **Build > Realtime Database > Create Database** →
   choose a region → start in **Test mode** (fine for a hackathon demo; lock
   it down with proper rules before any real deployment).
3. Click the gear icon → **Project settings** → scroll to "Your apps" → click
   the **Web** icon (`</>`) → register the app (nickname anything).
4. Firebase shows you a `firebaseConfig` object. Copy it.
5. Open `index.html` in this folder, find the `FIREBASE_CONFIG` block near
   the top of the `<script>` section, and paste your real `apiKey`,
   `databaseURL`, and `projectId` in place of the placeholders.

Until you do this, the app still runs — it just keeps each phone's data
local to itself (a "Local demo mode" banner will show).

## 2. Put it on the web (so your phone can install it)
GPS and "Add to Home Screen" both require **https** (or `localhost` for
testing) — opening the file directly (`file://`) will not allow those.
Easiest free options, pick one:

- **GitHub Pages**: push this folder to a GitHub repo → Settings → Pages →
  deploy from the `main` branch. You'll get a free `https://yourname.github.io/...`
  URL.
- **Netlify Drop**: go to https://app.netlify.com/drop and drag this whole
  folder in. It gives you a live https URL in seconds, no account required
  for a quick test.

## 3. Install it on your phone
- **Android (Chrome)**: open the URL → tap the ⋮ menu → "Add to Home
  screen" (or use the in-app "Install app" button under Settings once
  Chrome offers it).
- **iPhone (Safari)**: open the URL → tap the Share icon → "Add to Home
  Screen".

Now it has its own icon and opens full-screen like a real app.

## Files
- `index.html` — the whole app (fisherman + family views, GPS, SOS, alerts)
- `manifest.json` — app name/icons for installability
- `service-worker.js` — offline app-shell caching
- `icons/` — app icons

## Before this goes anywhere near production
- Lock down the Firebase Realtime Database rules (test mode is wide open).
- Add real authentication so a stranger can't see/edit someone else's boat.
- Replace the GPS-only distance model with your onboard GPS+GSM hardware
  feed once that's built, and wire the SOS button to an actual Coast
  Guard/marine-police alert channel.
