# Movie App

![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white) ![Dart](https://img.shields.io/badge/Dart-0175C2?style=flat-square&logo=dart&logoColor=white) ![Firebase](https://img.shields.io/badge/Firebase-FFCA28?style=flat-square&logo=firebase&logoColor=white) ![BLoC](https://img.shields.io/badge/BLoC-13B9FD?style=flat-square&logo=bloc&logoColor=white)

A Flutter movie-browsing app with Firebase auth, Hive local storage and clean-architecture feature modules.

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

Learning project (2024).

---

**Author:** [Yahia Omar](https://github.com/yahiaomarab) — Flutter & Applied AI Engineer · [LinkedIn](https://www.linkedin.com/in/yahia-omar-169830284/)
