# AIOLOS PWA

AIOLOS is a single-user, local-first personal dashboard. The application stores its data in browser LocalStorage.

## iPhone installation

A PWA must be opened from a secure HTTPS website to install reliably and use service-worker offline caching. A `file://` HTML file cannot register a service worker.

1. Put the contents of this folder on a static HTTPS host (for example, a private GitHub Pages repository or another static file host).
2. Open the resulting HTTPS address in Safari on the iPhone.
3. Tap Share → Add to Home Screen → Add.
4. Open AIOLOS from the Home Screen. After the first successful load, the app shell is cached for offline launches.

No server-side application, database, login, or API is used. Hosting only serves the static files. Your dashboard data remains in Safari's local browser storage on that device.

## Files

- `index.html` — application, styles, and JavaScript
- `manifest.webmanifest` — install metadata
- `sw.js` — offline app-shell cache
- `icons/` — Home Screen icons

## Important

Do not clear Safari website data if you want to preserve the dashboard's LocalStorage. Use AIOLOS Settings → Export backup periodically.
