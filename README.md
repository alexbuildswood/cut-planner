# Cut Planner

An installable web app (PWA) for planning board purchases and cut layouts.

## Files

- `index.html` — the app
- `manifest.webmanifest` — install metadata
- `sw.js` — service worker (offline support)
- `icon-192.png`, `icon-512.png`, `icon-512-maskable.png` — app icons
- `apple-touch-icon.png` — iOS home-screen icon

Keep all files in the same folder. The paths are relative, so a project subpath
(like `alexbuildswood.github.io/cut-planner/`) works without changes.

## Deploy to GitHub Pages

1. Put every file above in a repo (or a subfolder of one).
2. Push to GitHub.
3. Settings → Pages → deploy from the branch/folder.
4. Open the HTTPS URL. Service workers and install only work over HTTPS, which
   GitHub Pages provides.

## Install

- iPhone/iPad (Safari): Share → Add to Home Screen.
- Android/desktop (Chrome/Edge): install icon in the address bar, or menu → Install.

Once installed it opens standalone (no browser chrome) and works offline.

## Persistence

The app saves your parts, board, theme, and check-offs to the browser on the
device. They survive reloads and app restarts. Clearing site data resets it.
Check-offs reset when the cut layout actually changes (parts, stock, or kerf).

## Updating the app after a change

Edit `index.html`, then bump the cache name in `sw.js` (e.g. `cut-planner-v1`
to `cut-planner-v2`) and push. The new service worker replaces the old cache so
installed copies pick up the change on next launch.
