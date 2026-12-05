# Kototinder Pro

[Русский](README.md) · **English**

A Flutter app for browsing cats. Swipe through cards, like your favorites, and explore a breed guide. A coursework project covering onboarding, local authentication, and Clean Architecture.

## Overview

Browse cats in a Tinder-style interface. The app includes first-launch onboarding, registration and sign-in with Keychain storage, swipable cat cards, a breed list, and a breed detail screen.

## Features

### First-launch onboarding

- Multi-step horizontal pager
- Steps cover swiping to like or dislike, opening breed details, and browsing the breed list
- Cat animation between steps
- The flow appears once, until the user completes it

### Registration and sign-in

- Sign-in screen with email and password validation
- Registration screen with email, password, and password confirmation
- Password storage in Keychain through Flutter Secure Storage
- Authentication state persists across restarts
- Successful sign-in or registration opens the main screen

### Main screen by swiping through cats

- Random cat photo with the breed name
- Left and right swipes or like and dislike buttons
- Counter for liked cats
- Tap an image to open details
- Animated card transitions
- Preloaded queue of five cat photos

### Breed detail screen

- Full-size cat photo
- Breed name, origin, and life span
- Description and temperament chips
- Progress bars for breed traits

### Breed list

- Tab bar for switching between screens
- List of breeds with a brief description of each
- Tap a breed to open its details
- Pull to refresh

## Technical requirements

- **Clean Architecture** uses Data, Domain, and Presentation layers, keeps business logic out of the UI, and centralizes dependency injection in `AppContainer`.
- **API key** is passed through `--dart-define=CAT_API_KEY=...` when building or starting the app. The source does not contain the key.
- **Code** avoids Dart's null-assertion operator. The UI handles exceptions.
- **Tests** cover authentication validation, `signUp`, `signIn`, and `getCurrentUser`, plus widgets for the sign-in and registration screens.
- **CI** runs `flutter analyze` and `flutter test` through GitHub Actions.
- **Firebase Analytics** records successful and failed sign-in and registration attempts.

## Install and run

```bash
git clone https://github.com/Kleshny77/Kototinder.git
cd Kototinder
cp lib/firebase_options.example.dart lib/firebase_options.dart   # Once after cloning
flutter pub get
flutter run
```

**The Cat API key for breed information on the swipe screen**

- On [thecatapi.com](https://thecatapi.com), sign up or sign in, then open **Dashboard → API Key** to get a free key.
- Locally, run `cp .env.example .env` and add `CAT_API_KEY=...` to `.env`. The file is already in `.gitignore` and stays outside the repository.
- Start the app with `./run_with_api_key.sh` or `flutter run --dart-define=CAT_API_KEY=...`, replacing the placeholder with your own key.

### Build the APK

```bash
flutter build apk --release
```

The APK is at `build/app/outputs/flutter-apk/app-release.apk`.

## Dependencies

- `http` sends requests to The Cat API.
- `cached_network_image` caches images.
- `flutter_secure_storage` stores the password in Keychain.
- `shared_preferences` stores the onboarding flag and user ID.
- `provider` is optional and available for state management.

## Project structure

```text
lib/
├── core/
│   ├── config/
│   │   └── env.dart
│   └── di/
│       └── app_container.dart
├── data/
│   ├── datasources/
│   │   ├── auth_local_datasource.dart
│   │   ├── onboarding_local_datasource.dart
│   │   └── cat_remote_datasource.dart
│   └── repositories/
│       ├── auth_repository_impl.dart
│       ├── onboarding_repository_impl.dart
│       └── cat_repository_impl.dart
├── domain/
│   ├── entities/
│   │   └── auth_user.dart
│   └── repositories/
│       ├── auth_repository.dart
│       ├── onboarding_repository.dart
│       └── cat_repository.dart
├── presentation/
│   └── screens/
│       ├── onboarding_screen.dart
│       ├── login_screen.dart
│       └── signup_screen.dart
├── models/
│   ├── breed.dart
│   └── cat_image.dart
├── screens/
│   ├── swipe_screen.dart
│   ├── breed_detail_screen.dart
│   └── breeds_list_screen.dart
├── widgets/
│   └── ...
└── main.dart
```

## Screenshots

### Onboarding steps 1–3

| Step 1 | Step 2 | Step 3 |
|-------|-------|-------|
| ![Onboarding — swipe through cats](screenshots/onboard1.png) | ![Onboarding — breed details](screenshots/onboard2.png) | ![Onboarding — breed list](screenshots/onboard3.png) |

### Sign-in and registration

| Sign-in | Registration |
|------|--------------|
| ![Sign-in screen](screenshots/auth.png) | ![Registration screen](screenshots/rega.png) |

### Main app

| Swipe screen | Breed details | Breed list |
|---|---|---|
| ![Swipe screen](screenshots/main.png) | ![Breed details](screenshots/card.png) | ![Breed list](screenshots/list.png) |

## APK download

[Download the APK](https://drive.google.com/uc?export=download&id=removed-android-build).

**Local build:** `flutter build apk --release` produces `build/app/outputs/flutter-apk/app-release.apk`.

### Firebase Analytics

The app records successful and failed sign-in and registration attempts, sign-outs, cat likes and dislikes, breed views, and onboarding completion. See the [Firebase setup guide](docs/FIREBASE_SETUP.md).

## Firebase Analytics

Firebase is used for optional analytics. For your own deployment, use your project's client configuration and restrict the API key in Google Cloud to the Firebase services needed by that platform. Keep server keys and service account files outside the repository.
