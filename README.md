# KalbasovChat Android

Android WebView wrapper for the supplied KalbasovChat HTML page.

## Build
GitHub Actions runs on every push to `main` or `master`. Open the **Actions** tab, open the latest successful **Build Android APK** run, then download the `KalbasovChat-APK` artifact. The APK is a debug build.

## Project layout
- `app/src/main/assets/index.html` — supplied web app
- `app/src/main/java/com/kalbasovchat/app/MainActivity.kt` — WebView activity and Android file-save bridge
- `.github/workflows/build.yml` — automated APK build
