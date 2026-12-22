# Notes

A small offline notes app for the phone. Open it in the browser and use **Add to Home screen** to install it.

Live: https://nrvt-teck.github.io/notes-app/

- Notes are saved only on the device (browser localStorage). Nothing is sent to a server.
- Create and edit notes with autosave, search, tags and tag filters, pin a note, trash with restore, and JSON backup export/import.
- Works offline: a service worker caches the app shell.
- Dark mode follows the system, with a manual toggle.

No build step and no dependencies. Files: `index.html`, `manifest.webmanifest`, `sw.js`, `icon-192.png`, `icon-512.png`.
