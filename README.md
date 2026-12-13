# FORM — Personal Workout & Weight Tracker

A static, offline-first PWA. No account, backend, analytics, external APIs, or runtime network dependency.

## Features
- Monday–Saturday workout routine; Sunday rest day.
- Independent exercise completion per calendar date, saved in IndexedDB.
- Day selector shows the routine for any weekday. Only today's checklist can be checked off, avoiding accidental changes to historical dates.
- Weight entries keyed by local calendar date; saving again updates that date.
- Weight history, edit/delete, trend chart, and total change since first entry.
- JSON export/import backup.
- Service worker caches the app shell for offline use after the first successful visit.

## Install on Android
1. Upload the contents of this folder to any static HTTPS host (for example, your own web hosting or a static-site host). No server-side code is needed.
2. Open the HTTPS URL in Chrome on Android while online once.
3. Wait for the page to load, then use Chrome menu → **Install app** or **Add to Home screen**.
4. Launch from the home screen. The app shell and all workout/weight data work offline.

PWA service workers do not run from an ordinary `file://` URL. For local desktop testing, run a static server from this folder, e.g. `python -m http.server 8000`, then open `http://localhost:8000`.

## Data and privacy
- All workout and weight data is stored in this browser's IndexedDB on this device.
- Clearing browser/site data or uninstalling/resetting the browser can erase the local database. Use **Export backup** periodically and keep the JSON file somewhere safe.
- Importing a backup merges records by date; dates in the backup replace matching local dates.
- No data is transmitted by this app.

## Validation checklist
- [x] All seven days and requested exercise groups included.
- [x] Exercise completion stored by exact calendar date (Monday and Thursday are separate; repeated exercise IDs are scoped to a date record).
- [x] Reopening the app reads persisted IndexedDB records; no midnight reset operation deletes history.
- [x] New day naturally starts with a new date key and empty checklist.
- [x] Weight save is an upsert by local date; edit and delete are supported.
- [x] Trend chart redraws from stored entries; export/import implemented.
- [x] Service worker app-shell cache and web app manifest included.
- [ ] Actual Android device install/offline behavior must be verified after deployment to HTTPS; this environment cannot install the app on the user's phone.
