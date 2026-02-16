# Salah Route

iOS (and cross-platform) app built with Flutter.

## Why Flutter on Windows?

- **Xcode** only runs on macOS, so it can't be used for development on Windows.
- **Flutter** lets you do all day-to-day development on Windows: edit code, run on Android/Chrome/Windows, and use hot reload. When you need an iOS build (device test or App Store), use a Mac or a cloud Mac (e.g. GitHub Actions, Codemagic).

## Getting Started

### Run on Windows (from this machine)

```bash
flutter run -d windows
```

### Run on Chrome (quick UI testing)

```bash
flutter run -d chrome
```

### Run on Android (with device/emulator connected)

```bash
flutter run -d android
```

### Building for iOS

iOS builds require macOS (Xcode). Options:

1. Use a Mac for `flutter build ios` and App Store submission.
2. Use CI/CD with a macOS runner (e.g. GitHub Actions, Codemagic) to build and sign the iOS app from this repo.

### Project layout

- **`lib/main.dart`** – App entry and main UI; start here.
- **`ios/`** – iOS project (open in Xcode on a Mac when needed).
- **`android/`** – Android project.
- **`pubspec.yaml`** – Dependencies and assets.

## Resources

- [Flutter docs](https://docs.flutter.dev/)
- [Learn Flutter](https://docs.flutter.dev/get-started/learn-flutter)
- [Write your first Flutter app](https://docs.flutter.dev/get-started/codelab)
