# MOVEWIN — international demo

English is the default language; use the IT button to switch to Italian.

## Included
- Responsive PWA layout
- Home, sample challenges, fictional demo leaderboard and Premium preview
- Local demo points stored on the current device
- Manifest and service worker for installability/offline shell
- Proposed Premium price: €9.99/month (no payment processing)

## Important limitations
This is a front-end demonstration, not a live commercial service. It has no real user accounts, cloud sync, verified step tracking, live competitions, payment processing, or funded prizes. Demo points are stored locally and can be changed/reset by the user. Do not treat them as money or valuable rewards.

## Publish free with GitHub Pages
1. Create a public GitHub repository named `MOVEWIN`.
2. Upload the contents of this folder to the repository root (not the ZIP itself).
3. Open repository Settings → Pages.
4. Under Build and deployment, choose Deploy from a branch, branch `main`, folder `/ (root)`, then Save.
5. Wait for GitHub Pages to publish. The site address will be shown in Settings → Pages.
6. Open that HTTPS address in Chrome on Android, then use the browser menu → Add to Home screen / Install app.

The PWA install and service worker require HTTPS or localhost. Opening `index.html` directly from Downloads is only a basic preview.

## Before a public commercial launch
Add secure authentication and a server-side points ledger, database rules, privacy and terms pages, account deletion, abuse prevention, accessibility/localization review, and payment/subscription integration. Confirm any partner rewards before advertising them.
