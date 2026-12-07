# MabyCraft Android

MabyCraft 0.8.5 packaged as a fullscreen Android WebView app. The activity is locked to landscape orientation.

## Build the APK with GitHub Actions
1. Upload the contents of this folder to the root of `MabyTM/MabyTM-IO` and replace the old project files when GitHub asks.
2. Open the repository's **Actions** tab.
3. Run **Build Maby.io APK** (or wait for the push build).
4. Open the completed workflow run and download the `Maby-io-debug-apk` artifact.
5. Extract the artifact ZIP and install `app-debug.apk` on Android.

The game is bundled as `app/src/main/assets/index.html`. Three.js is currently loaded from jsDelivr, so the first run needs an internet connection.
