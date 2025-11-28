# Prime Institute WebView - Android Studio Project

This is a minimal Android Studio project that opens your website inside a WebView.

**Default URL:** https://www.picstshopian.in/

## How to build APK

1. Install Android Studio (Electric Eel or Flamingo recommended).
2. Open this folder (`PrimeInstituteWebViewProject`) as a project in Android Studio.
3. Let Gradle sync and install required components.
4. Connect an Android device or start an emulator.
5. Build > Build Bundle(s) / APK(s) > Build APK(s).
6. After build completes, locate the APK in `app/build/outputs/apk/debug/`.

## To change the website URL
Edit `app/src/main/res/values/strings.xml` and change the `home_url` string.

## Notes
- The project uses Kotlin and AndroidX.
- The project includes `INTERNET` permission.
