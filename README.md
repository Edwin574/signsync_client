# SignSync

SignSync is a Flutter application focused on bridging communication between deaf and non-deaf users with live sign translation workflows and an onboarding/authenticated app experience.

## Features

- Welcome, sign-up, login, and get-started flows
- Splash/token-based session routing
- Home dashboard with feature cards
- Camera-based sign language translation module
- FAQ and profile sections

## Tech Stack

- Flutter (Dart, SDK `^3.7.0`)
- Core packages: `camera`, `http`, `shared_preferences`, `jwt_decoder`, `image`
- Multi-platform targets: Android, iOS, Web, Windows, Linux, macOS

## Project Structure

```text
signsync/
├─ lib/
│  ├─ main.dart            # App entry, routes, splash/token navigation
│  ├─ home.dart            # Main authenticated home screen
│  ├─ login.dart           # Login screen
│  ├─ signup.dart          # Sign up screen
│  ├─ get_started.dart     # Intro/get-started flow
│  ├─ sl_translator.dart   # Sign language translation flow
│  ├─ faqs.dart            # FAQ screen
│  ├─ profile.dart         # Profile screen
│  └─ auth_wrapper.dart    # Auth/session wrapper logic
├─ assets/                 # Images and static assets
├─ test/                   # Widget tests
├─ android/ ios/ web/
├─ linux/ macos/ windows/  # Platform runners
├─ pubspec.yaml            # Dependencies and asset declarations
└─ analysis_options.yaml   # Lints and static analysis rules
```

## Prerequisites

- Flutter SDK installed and available in PATH
- Dart SDK (bundled with Flutter)
- Platform tooling as needed:
	- Android Studio + Android SDK for Android
	- Xcode for iOS/macOS (macOS only)

Verify your setup:

```bash
flutter doctor
```

## Setup

```bash
flutter pub get
```

## Run

List connected devices:

```bash
flutter devices
```

Run the app:

```bash
flutter run
```

## Test

```bash
flutter test
```

## Build

Examples:

```bash
flutter build apk
flutter build appbundle
flutter build ios
flutter build web
```

## Code Quality

```bash
flutter analyze
```

## Notes

- Keep generated artifacts (like `build/`, `.dart_tool/`) out of source control.
- Update `pubspec.yaml` when adding assets or dependencies.
