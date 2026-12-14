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

## Android SDK setup

The manually triggered workflow in `.github/workflows/android-sdk.yml` provisions Java 17 and Android SDK 35, build tools, NDK, and CMake on a GitHub Actions runner. Run it from **Actions > Prepare Android SDK > Run workflow**. The SDK is installed only for that temporary runner; this repository does not yet contain an Android project for Gradle to build.

## Backend requirement

The hub frontend references `/auth/exchange`, `/rooms/*`, and `/ws/{roomId}` endpoints. GitHub Pages does not provide these services. The interface requires a separately hosted HTTPS API and secure WebSocket server before room and authentication controls can work.
