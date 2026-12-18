RISHI'S TIC TAC TOE — PWA PACKAGE

Files:
- index.html: your original game, with PWA install/offline support added
- manifest.json: app name, icon, and standalone display settings
- service-worker.js: caches the game for offline use
- icons/: app icons

HOW TO PUBLISH FOR FREE WITH GITHUB PAGES
1. Create/sign in to a GitHub account.
2. Create a NEW PUBLIC repository, e.g. rishis-tic-tac-toe.
3. Upload all files/folders from this package (not the ZIP itself).
4. In repository Settings > Pages, select Deploy from a branch.
5. Select branch main and folder /(root), then Save.
6. Wait for GitHub Pages to publish the HTTPS website.
7. Open the published HTTPS link on Android in Chrome.
8. Use Chrome menu > Install app (or Add to Home screen).

IMPORTANT
- PWA installation and service workers require HTTPS (GitHub Pages provides HTTPS).
- The original game logic, design, modes and sounds are preserved.
- Offline support becomes available after the first successful visit and cache setup.
- This creates an installable web app, not a signed Android APK.
- For an APK, the hosted PWA can later be packaged with PWABuilder.
