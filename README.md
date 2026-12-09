# ASA Daily Cash Manager — আশা দৈনিক ক্যাশ

Offline-first Bengali cash ledger for Android and the web. The Android app is a Jetpack Compose shell around the bundled local PWA, so the same interface and calculations work without a network connection.

## Build the Android APK

1. Open this repository in Android Studio (JDK 17; Android SDK 35).
2. Allow Gradle sync, then run `./gradlew assembleDebug` (Windows: `gradlew.bat assembleDebug`).
3. APK: `app/build/outputs/apk/debug/app-debug.apk`.

The project uses the Android Gradle plugin 8.7.3 and Kotlin 2.0.21. Android Studio can generate the Gradle wrapper if one is not already present.

## Run/install the PWA

Open `app/src/main/assets/index.html` directly for local use, or serve this directory over HTTPS/localhost to enable installation and the service worker. No CDN, remote fonts, analytics, login, or network API is used. Data stays in browser local storage. Export a JSON backup regularly.

## Safety note

Local browser/app storage is not encrypted backup storage and may be cleared by the OS. Export backups and keep them somewhere safe. The app catches storage and import/export errors and reports them in the UI.
