# CalBalance PWA

Daily calorie balance tracker — a Progressive Web App.

## Quick Deploy to GitHub Pages

### 1. Create a GitHub repo

Go to [github.com/new](https://github.com/new) and create a new repo (e.g. `calbalance`).

### 2. Push the files

```bash
cd calbalance-pwa
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/calbalance.git
git push -u origin main
```

### 3. Enable GitHub Pages

1. Go to your repo → **Settings** → **Pages**
2. Under "Source", select **Deploy from a branch**
3. Branch: `main`, folder: `/ (root)`
4. Click **Save**
5. Wait 1–2 minutes, your app will be live at:
   `https://YOUR_USERNAME.github.io/calbalance/`

### 4. Install on your phone

1. Open the URL in Safari (iOS) or Chrome (Android)
2. **iOS**: Tap Share → "Add to Home Screen"
3. **Android**: Tap the browser menu → "Install app" or "Add to Home Screen"

The app will now launch fullscreen like a native app and work offline.

## Project Structure

```
calbalance-pwa/
├── index.html          # Full app (React + Babel standalone)
├── manifest.json       # PWA manifest
├── sw.js               # Service worker (offline support)
├── icons/
│   ├── icon-192.png
│   ├── icon-512.png
│   └── icon-maskable-512.png
└── README.md
```

## Tech Stack

- React 18 (via CDN)
- Babel standalone (JSX compilation in browser)
- localStorage for data persistence
- Service Worker for offline caching
- No build step required

## Updating

Just edit `index.html` and push. To bust the service worker cache, increment `CACHE_NAME` in `sw.js` (e.g. `calbalance-v2`).
