# Building Royal Rummy Club Android APK

This folder contains the complete self-contained web application (`www/index.html`) pre-configured for **Capacitor (Android)** and **GitHub Actions**.

## Option 1: Build Locally with Android Studio
1. Install **Node.js (v18+)** and **Android Studio**.
2. Open a terminal in this folder and run:
   ```bash
   npm install
   npx cap add android
   npx cap sync android
   npx cap open android
   ```
3. In Android Studio, click **Build → Build Bundle(s) / APK(s) → Build APK(s)**.
4. Your installable APK will be created at:
   `android/app/build/outputs/apk/debug/app-debug.apk`

## Option 2: Build APK in the Cloud (No Android Studio Needed)
1. Upload this folder to a new GitHub repository (`main` branch).
2. Open the **Actions** tab on GitHub — the included `.github/workflows/build-apk.yml` workflow will automatically compile the Android APK.
3. Download `royal-rummy-debug-apk` from the workflow run artifacts and install `app-debug.apk` on your Android phone.
