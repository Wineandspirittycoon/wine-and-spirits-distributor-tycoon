# Wine and Spirits Distributor Tycoon

A standalone Chicagoland 3-tier wine, spirits, beer & RTD distribution simulator featuring 50 suppliers, 890 SKUs, interactive putty territories, chain resets, KAM & Brand Manager teams, Union CBA bargaining, Summer Interns, QBR scorecards, and Deals Decked deal-sheet integration.

## 1. Play Offline Immediately (Zero Setup)
- **Windows:** Double-click `LAUNCH_GAME.bat` or `index.html`.
- **Mac:** Double-click `LAUNCH_GAME.command` or `index.html`.
- **Linux:** Double-click `index.html` (or run `xdg-open index.html`).

No server or installation is required — your save automatically persists in your browser's local storage.

## 2. Install as a Phone or Desktop App (PWA)
When hosted over HTTPS (such as **GitHub Pages**):
- **iPhone / iPad (Safari):** Tap **Share** → **Add to Home Screen**.
- **Android (Chrome):** Tap the menu (`⋮`) → **Install App** / **Add to Home Screen**.
- **Windows / Mac (Chrome / Edge):** Click the **Install** icon in the address bar to launch it full-screen like a native app.

## 3. Play Live on GitHub Pages
Once uploaded to your GitHub repository with **Settings → Pages → Branch: `main` / `/ (root)`**, your live playable link is:
`https://<your-username>.github.io/wine-and-spirits-distributor-tycoon/`

## Optional: Native `.exe` / `.app` Desktop Installer
Because the entire game runs cleanly from `index.html`, you can wrap this folder with **Electron** (`electron-builder`) or **Tauri** later if you ever want a signed standalone `.exe` or `.app` installer.

## Package Contents
- `index.html` — Complete self-contained game
- `manifest.json` — PWA app manifest
- `sw.js` — Offline service worker
- `icon-192.png`, `icon-512.png` — App icons
- `LAUNCH_GAME.bat` — Windows double-click launcher
- `LAUNCH_GAME.command` — Mac double-click launcher
- `README.md` — Instructions & setup guide
