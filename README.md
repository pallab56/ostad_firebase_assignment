# Task Manager — Firebase Assignment

A Flutter task management app built with Firebase for the backend, BLoC for state management, and local + push notifications.

---

## Features

- **Authentication** — Email/password sign-up & sign-in, Google Sign-In via Firebase Auth
- **Task CRUD** — Create, read, update, and delete tasks stored in Cloud Firestore
- **Priority levels** — High, Medium, Low with visual indicators
- **Course tagging** — Associate tasks with a specific course
- **Due dates** — Date picker with formatted display
- **Task filtering** — Filter tasks by status or priority
- **Push notifications** — Firebase Cloud Messaging (foreground, background, and terminated states)
- **Local notifications** — Scheduled and instant local notifications via `flutter_local_notifications`
- **FCM token sync** — Automatically saves the device FCM token to Firestore
- **Splash screen** — Checks auth state before routing

---

## Tech Stack

| Layer | Technology |
|---|---|
| Framework | Flutter 3.x (Dart ^3.13) |
| State Management | flutter_bloc |
| Auth | Firebase Auth + Google Sign-In |
| Database | Cloud Firestore |
| Push Notifications | Firebase Cloud Messaging |
| Local Notifications | flutter_local_notifications + timezone |
| Analytics | Firebase Analytics |
| UI Utilities | flutter_screenutil, shimmer, flutter_spinkit |

---

## Project Structure

```
lib/
├── main.dart
├── global.dart               # App-level initialization
├── splash_screen.dart
├── firebase_options.dart
├── common/
│   ├── routes/               # AppNavigator (global nav key)
│   ├── service/              # Push & local notification services, FCM token sync
│   ├── value/                # App colors
│   └── widget/               # Shared widgets (toast, icons)
└── features/
    ├── auth/
    │   ├── service/          # Firebase auth service
    │   ├── sign_in/          # Sign-in screen + BLoC
    │   └── sign_up/          # Sign-up screen + BLoC
    └── task/
        ├── model/            # Task data model
        ├── controller/       # Task & form controllers
        ├── view/             # Task list, add, edit screens
        ├── widgets/          # Task card, filter bar, header
        │   └── form/         # Reusable form field widgets
        └── constants/        # Priority styles, colors, course options
```

---

## Getting Started

### Prerequisites

- Flutter SDK `>=3.13`
- A Firebase project with **Authentication**, **Firestore**, **FCM**, and **Analytics** enabled

### Setup

1. **Clone the repo**

   ```bash
   git clone <repo-url>
   cd task_manager_firebase_assignment
   ```

2. **Install dependencies**

   ```bash
   flutter pub get
   ```

3. **Configure Firebase**

   Run the FlutterFire CLI to generate `firebase_options.dart`:

   ```bash
   flutterfire configure
   ```

4. **Run the app**

   ```bash
   flutter run
   ```

---

## Dependencies

```yaml
flutter_bloc: ^9.1.1
firebase_core: ^4.15.0
firebase_auth: ^6.7.0
google_sign_in: ^7.2.0
cloud_firestore: ^6.10.0
firebase_messaging: ^16.7.0
firebase_analytics: ^12.6.0
flutter_local_notifications: ^22.3.1
timezone: ^0.11.1
flutter_screenutil: ^5.9.3
shimmer: ^4.0.0
flutter_spinkit: ^5.2.2
fluttertoast: ^10.0.2
intl: ^0.20.3
```

---

## License

This project is for educational purposes as part of a Flutter course assignment.
