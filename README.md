# XboxPS4Crossapp

A static Xbox/PlayStation cross-play hub published with GitHub Pages.

## Pages

- [`index.html`](index.html) - the cross-play room hub
- [`psn00bsdk.html`](psn00bsdk.html) - PSn00bSDK documentation

## Local preview

```sh
python3 -m http.server 8000
```

Open `http://localhost:8000/`.

## Deployment

The workflow in `.github/workflows/pages.yml` deploys the static site when changes are pushed to `main`.

In repository **Settings > Pages**, choose **GitHub Actions** as the deployment source.

## Backend requirement

The hub frontend references `/auth/exchange`, `/rooms/*`, and `/ws/{roomId}` endpoints. GitHub Pages does not provide these services. The interface requires a separately hosted HTTPS API and secure WebSocket server before room and authentication controls can work.
