# Sondage DZ — demo app (Android)

A WebView wrapper around the interactive MVP simulation (app/src/main/assets/index.html).
All data stays in memory on the phone; nothing is sent to a server.

## Build
- Android Studio: File > Open > this folder, wait for sync, then Build > Build App Bundle(s) / APK(s) > Build APK(s).
- GitHub: push this folder to a private repo; the "Build APK" workflow produces SondageDZ-apk in the run's Artifacts.
- Command line (Android SDK installed): ./gradlew assembleDebug
Output: app/build/outputs/apk/debug/app-debug.apk
