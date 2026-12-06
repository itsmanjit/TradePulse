# TradePulse Android Project

This project wraps your latest `trading_journal.html` inside a native Android WebView app with local storage (`localStorage`) enabled and JSON file import support.

## Option 1: Build APK without Android Studio (GitHub Actions — Free)
1. Create a new repository on GitHub and upload all files from this folder.
2. Open the **Actions** tab in your GitHub repository.
3. Click the **Build Android APK** workflow run once it finishes (~2 minutes).
4. Download the **TradePulse-APK** artifact (`app-debug.apk`) and transfer it to your Android phone to install.

## Option 2: Build APK in Android Studio
1. Open this folder in **Android Studio**.
2. Wait for Gradle Sync to finish.
3. Go to **Build → Build Bundle(s) / APK(s) → Build APK(s)**.
4. Copy `app/build/outputs/apk/debug/app-debug.apk` to your Android phone and install it.

> Note: Because the HTML app loads Tailwind CSS, Chart.js, and Lucide icons from CDNs, your phone needs an internet connection the first time it opens (or when not cached). All your trade data is stored locally on the phone.
