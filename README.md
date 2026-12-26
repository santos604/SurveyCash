# SurveyCash PWA

SurveyCash is a fictional classroom cybersecurity exercise. It demonstrates survey-reward interfaces and advance-fee scam warning signs.

## Files
- `index.html` — website and interactive sample surveys
- `manifest.json` — installable app metadata
- `service-worker.js` — app-shell caching for basic offline access
- `icons/` — 192px and 512px app icons

## Publish with GitHub Pages
1. Create a GitHub repository named `SurveyCash`.
2. Upload all files and the `icons` folder, preserving this structure.
3. Open **Settings → Pages**.
4. Under Build and deployment, choose **Deploy from a branch**.
5. Select branch `main` and folder `/ (root)`, then Save.
6. Wait for GitHub Pages to publish the HTTPS website.

## Install on Android
1. Open the published HTTPS website in Chrome.
2. Use the **Install app** button if it appears; otherwise open Chrome's ⋮ menu and choose **Install app** or **Add to Home screen**.
3. Confirm installation. The SurveyCash icon will appear with other apps.

## Important
- The site is clearly disclosed as a fictional classroom exercise.
- Balances and survey rewards are illustrative only.
- The withdrawal flow is a warning-sign demonstration only.
- No real M-Pesa/STK Push, payment collection, credential collection, or real earnings are implemented.
- The service worker caches the app shell. First load and installation require an internet connection.
