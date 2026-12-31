# Movie App

![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white) ![Dart](https://img.shields.io/badge/Dart-0175C2?style=flat-square&logo=dart&logoColor=white) ![Firebase](https://img.shields.io/badge/Firebase-FFCA28?style=flat-square&logo=firebase&logoColor=white) ![BLoC](https://img.shields.io/badge/BLoC-13B9FD?style=flat-square&logo=bloc&logoColor=white)

A Flutter movie-browsing app with Firebase auth, Hive local storage and clean-architecture feature modules.

![Movie app artwork](assets/images/movie.png)

_App artwork from the repo — not a screenshot._

## Features

- Feature modules under `lib/features/` with a shared `core/` layer
- Firebase Authentication with phone-number sign-in
- Local persistence with Hive, settings with SharedPreferences
- Navigation with go_router, responsive sizing with flutter_screenutil
- Dio networking with dartz functional error handling

## Tech Stack

- Flutter · Dart · flutter_bloc · go_router
- Firebase Auth · Hive · Dio

## Getting Started

```bash
flutter pub get
flutter run
```

Checks:

```bash
flutter analyze
flutter test
```

## Status

Learning project (2024). Requires Firebase (Auth/Firestore/Storage) and a TMDB API key passed at run time — the previously hardcoded key was removed from source in this pass, so run with `flutter run --dart-define=TMDB_API_KEY=<your-key>` (rotate the old key, it remains in git history). `test/widget_test.dart` is commented out. Verified (2026-12-31): `flutter pub get` succeeds and `flutter analyze` reports 0 errors after fixing a case-sensitive import (`tv-Airing-repo.dart` -> `tv-airing-repo.dart`). A web build on the newest Flutter (3.50) currently fails inside the old `font_awesome_flutter` 10.x dependency (`IconData` is now a final class); upgrading that package is a breaking change, so no web screenshot is claimed.
---

**Author:** [Yahia Omar](https://github.com/yahiaomarab) — Flutter & Applied AI Engineer · [LinkedIn](https://www.linkedin.com/in/yahia-omar-019b70238/)
