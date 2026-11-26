# SpareTrack — digital delivery note for ship spares

A Progressive Web App (PWA) that replaces the paper delivery note with a live digital record.
Each person in the chain signs off on their phone:

| # | Who | Action in app | Status after |
|---|-----|---------------|--------------|
| 1 | Warehouse staff | Fill in the delivery note → **Dispatch** | Dispatched |
| 2 | Boat master | Check count, finger-sign → **Confirm loaded** | On boat |
| 3 | Ship personnel | Check items, finger-sign, tick → **Accept delivery** | Delivered to ship |
| 4 | Office | Add ERP ref → **Record** | Recorded |

The office dashboard updates as soon as each step is signed. If there is no signal at sea, the step is saved on the phone and syncs automatically when signal returns.

## Files

| File | Purpose |
|------|---------|
| `index.html` | The whole app (UI, logic, signature pad, hash chain, data layer) |
| `firebase-config.js` | Paste your Firebase web config here to switch to live mode |
| `manifest.webmanifest`, `icon-*.png`, `icon.svg` | Lets phones install it with "Add to Home Screen" |
| `sw.js` | Service worker: caches the app so it opens with no signal |
| `firestore.rules` | Security rules: handoffs can be added, but nobody can delete or rewrite them |
| `tests/e2e.py` | Automated end-to-end test (Playwright) |

## Two data modes

1. **Local demo mode** (default, nothing to set up). Data is kept in the browser. Open the app in four browser tabs, one per role, to role-play. Use **Simulate no signal** to test offline.
2. **Firebase mode** (free Spark plan). Data is shared live across every phone.

## Deploy free in about 10 minutes

### A. Host on GitHub Pages
1. Create a public GitHub repository, e.g. `sparetrack`.
2. Upload every file in this folder to the repository root.
3. Go to Settings → Pages → Source: *Deploy from a branch* → `main` / root → Save.
4. Open `https://<your-username>.github.io/sparetrack/`. HTTPS is required for the service worker and GPS.

### B. Turn on Firebase (optional, makes it multi-phone)
1. Go to console.firebase.google.com → Add project (you can turn Analytics off).
2. Build → Firestore Database → Create database → start in **production mode** → pick a region near you (e.g. `me-central1`).
3. Rules tab → paste the contents of `firestore.rules` → Publish.
4. Project settings → Your apps → Web (`</>`) → register the app → copy the `firebaseConfig` object.
5. Paste the values into `firebase-config.js`, then commit. The footer will now say *Firebase Firestore (live…)*.

Firestore's offline cache (`persistentLocalCache`) queues writes with no signal and syncs them when the phone reconnects.

### C. Install on a phone
Open the link in Chrome (Android) or Safari (iPhone) → **Add to Home Screen**. The app opens full-screen and works offline.

## Run the end-to-end test locally
```bash
python3 -m http.server 8765        # in this folder
pip install playwright && playwright install chromium
python3 tests/e2e.py               # edit BASE / executable_path if needed
```

## Prototype limits
- No logins. Anyone with the link can pick any role. Use Firebase Auth or phone OTP before real use.
- The hash chain proves a record has not been edited. It is not a distributed blockchain (see the report).
- Signatures and photos are stored inside the record as compressed images. For heavy use, move them to Cloud Storage.
