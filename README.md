# Bean Log

Bean Log is a small, installable web app for tracking coffee beans, ratings,
notes, and photos. It runs entirely in the browser and stores data locally;
no account or backend is required.

## Features

- Search and filter beans by name, roaster, rating, or notes
- Track dates, ratings, and optional notes for each purchase
- Attach multiple photos to individual beans
- Import a Beanconqueror `.zip` or `.json` backup
- Export complete backups with or without photos
- Restore a Bean Log backup
- Use the app offline after it is first loaded
- Install it as a standalone app on supported phones and desktops
- Use the browser or device back button/gesture to close dialogs and stay in the app

## Run locally

Serve the repository with any static web server. For example:

```sh
python -m http.server 8000
```

Open `http://localhost:8000/`. Static hosting at the repository root is
required for the manifest and service worker to work.

For a permanent setup, publish the repository with GitHub Pages or another
static host that serves the files over HTTPS.

## Data storage

Bean Log uses IndexedDB in the current browser profile:

- Bean records and settings are stored in the `beanlog` database
- Photos are stored separately in IndexedDB
- Data is not synchronized between devices
- Clearing site data removes Bean Log's data and can also remove data belonging
  to other apps hosted on the same site/origin

Use **Settings > Export with photos** regularly, then keep the downloaded JSON
somewhere separate from the browser/device (for example, in a backed-up files
folder or cloud drive). Confirm the download completed. The exported JSON can
be restored through **Settings > Restore backup**; restoring replaces current
Bean Log data.

Avoid clearing all browser/site data as a way to reset Bean Log: browsers apply
that action to the whole origin, not just this app. Bean Log's service worker
only removes its own named Cache Storage entries during updates, but this
cannot protect IndexedDB (or other origin-wide browser storage) if site data is
cleared.

## Importing from Beanconqueror

In the app's Settings panel, select the Beanconqueror backup:

- `.zip` and `.json` exports are supported
- Existing beans are identified by Beanconqueror UUID
- Re-importing does not create duplicates
- Photo files can be selected alongside a backup
- Only bean records are imported

To import photos, select the backup and matching image files together. Names
matching Beanconqueror image attachments are linked to the bean record.

## Offline use

The service worker caches the app shell for offline use. After the app has been
opened once, the browser should serve it from cache when disconnected.

When deploying updates, the service worker activates the new cache and removes
older Bean Log caches. Reload once after deployment if an open tab continues to
show the previous version.

## Files

- `index.html` - app interface and client-side logic
- `manifest.webmanifest` - PWA metadata and app icons
- `sw.js` - offline cache and update behavior
- `icon-192.png` - standard PWA icon
- `icon-512.png` - large PWA icon
