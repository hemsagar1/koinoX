<div align="center">

# KoinoX

**One Campus, One Management**

🚧 **Work in progress · Flutter prototype**

A Flutter campus-management prototype that brings student services and administrative workflows into a single experience.

![Flutter](https://img.shields.io/badge/Flutter-02569B?logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-0175C2?logo=dart&logoColor=white)
![Status](https://img.shields.io/badge/status-prototype-orange)

</div>

## Overview

KoinoX explores a unified digital experience for everyday campus life. Students can discover campus information, submit service requests, and raise complaints; administrators can manage campus notices, events, and service workflows.

> **Development status:** This repository is a Flutter prototype using mock data and local persistence. Login, role selection, and offline synchronization are demonstration flows, not production authentication or server-backed synchronization. Do not use real student data in this prototype.

## Features in the current codebase

| Area | Capabilities |
| --- | --- |
| Student experience | Onboarding, login interface, and student home |
| Campus communication | Notices, events, registrations, and notifications |
| Student services | Bonafide and gate-pass requests |
| Complaint management | Raise complaints, track status, and confirm resolution |
| Administration | Admin dashboard and management of notices, events, and requests |
| Offline demonstration | Local complaint persistence and simulated pending-sync flow |
| User interface | Material 3 light and dark themes |

## Technology stack

- **Flutter / Dart** — application UI and logic
- **Provider** — application state management
- **SharedPreferences** — local storage for prototype workflows
- **intl** — internationalization utilities
- **flutter_test** — widget testing

## Getting started

### Prerequisites

- Flutter SDK with a Dart version compatible with `^3.13.3` (as declared in `pubspec.yaml`)
- Git
- A configured Android, iOS, or web development target

Check your development environment:

```bash
flutter doctor
```

Clone and run the project:

```bash
git clone https://github.com/hemsagar1/koinoX.git
cd koinoX
flutter pub get
flutter run
```

For web development:

```bash
flutter run -d chrome
```

### Development checks

```bash
flutter analyze
flutter test
```

## Project structure

```text
lib/
├── main.dart              # Application entry point
├── app/
│   ├── routes/           # Route definitions
│   └── theme/            # Light and dark application themes
├── core/
│   ├── models/           # Domain models
│   ├── constants/        # Shared app constants
│   └── services/         # State, mock data and local persistence
├── features/             # Student-facing screens and flows
└── admin/                # Administrative screens
assets/images/            # Application assets
test/                     # Widget smoke test
```

## Suggested next steps

- Integrate secure authentication and server-enforced role permissions.
- Replace mock data with a real backend and database.
- Implement reliable offline synchronization.
- Expand automated tests around student and administrator flows.
- Add a reproducible release process and screenshots of each verified feature.

## Contributing

Contributions are welcome! Try a student or administrator workflow with sample data and report any issues, improve the docs, or add a test. See [CONTRIBUTING.md](CONTRIBUTING.md) for development and review guidance.

## Maintainer

[Hemsagar Sahu](https://github.com/hemsagar1)
