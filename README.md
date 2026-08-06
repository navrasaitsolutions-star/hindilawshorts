# Hindi Law Shorts App

A Flutter Android wrapper app for [hindilawshorts.in](https://hindilawshorts.in/) that can be prepared for Play Store publishing.

## Features

- Loads the existing Hindi Law Shorts website inside a native Flutter WebView.
- Shows loading progress and a friendly offline/error state.
- Supports Android back navigation inside the WebView history.
- Opens non-HTTP schemes, such as phone, email, and WhatsApp links, in external Android apps.
- Includes Android app metadata, launcher name, internet permission, and release signing placeholders.

## Getting started

Install Flutter, then run:

```bash
flutter pub get
flutter run
```

## Build a Play Store release

1. Create a keystore and keep it outside version control.
2. Copy `android/key.properties.example` to `android/key.properties` and fill in your signing values.
3. Update the app id/version in `pubspec.yaml` and `android/app/build.gradle` when needed.
4. Build an Android App Bundle:

```bash
flutter build appbundle --release
```

Upload `build/app/outputs/bundle/release/app-release.aab` to Google Play Console.
