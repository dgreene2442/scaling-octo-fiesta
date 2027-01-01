# AIOLOS PWA

AIOLOS is a single-user, local-first personal dashboard. Its application data is stored in browser LocalStorage.

## Deploying updates with GitHub Pages

Upload the contents of this folder to the root of the GitHub repository and commit to the branch configured in GitHub Pages (typically `main`).

The icon files are intentionally at the repository root:
- `icon-192.png`
- `icon-512.png`

## iPhone installation

Open the GitHub Pages HTTPS address in Safari, then use Share → Add to Home Screen. Choose “Open as Web App” if Safari offers that option.

The service worker caches the app shell after the first successful load for offline launches. Hosting serves only static files; there is no application backend, account, or cloud database.

## Data

Dashboard data remains in the browser's local storage on the device. Do not clear website data if you want to preserve it. Use AIOLOS Settings → Export backup periodically.
