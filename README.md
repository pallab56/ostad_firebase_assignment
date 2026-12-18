<div align="center">

# Task Manager

**A cross-platform Flutter task management application powered by Firebase Auth, Cloud Firestore, BLoC, and real-time notifications.**

[![Flutter](https://img.shields.io/badge/Flutter-3.x-02569B?logo=flutter&logoColor=white)](https://flutter.dev)
[![Dart](https://img.shields.io/badge/Dart-%5E3.13.0-0175C2?logo=dart&logoColor=white)](https://dart.dev)
[![Firebase](https://img.shields.io/badge/Firebase-Backend-FFCA28?logo=firebase&logoColor=black)](https://firebase.google.com)
[![BLoC](https://img.shields.io/badge/State-flutter__bloc-4B32C3)](https://bloclibrary.dev)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](#license)

[Overview](#overview) · [Screenshots](#screenshots) · [Features](#features) · [Architecture](#architecture) · [Getting Started](#getting-started)

</div>

---

## Overview

Task Manager is a structured Flutter application built around a feature-first architecture with Firebase as the backend. Users can authenticate using email/password (with email verification) or Google Sign-In, manage personal tasks synced in real time via Cloud Firestore, and receive both local and push notifications across foreground, background, and terminated app states.

---

## Screenshots

| Splash Screen | Sign In | Sign Up |
| :---: | :---: | :---: |
| <img src="screenshot/splash_screen.png" alt="Splash Screen" width="230"/> | <img src="screenshot/sign_in.png" alt="Sign In" width="230"/> | <img src="screenshot/sign_up.png" alt="Sign Up" width="230"/> |

| Task List | Add Task | Edit Task |
| :---: | :---: | :---: |
| <img src="screenshot/task_list.png" alt="Task List" width="230"/> | <img src="screenshot/add_task.png" alt="Add Task" width="230"/> | <img src="screenshot/edit_task.png" alt="Edit Task" width="230"/> |

> Place each captured screen inside the `screenshot/` directory using the filenames referenced above (`splash_screen.png`, `sign_in.png`, `sign_up.png`, `task_list.png`, `add_task.png`, `edit_task.png`).

---

## Features

**Authentication & Session**
- Email/password registration and sign-in with automatic email verification via Firebase Auth
- Google Sign-In integration using `google_sign_in`
- Auth-aware splash screen that routes directly to the dashboard or sign-in flow
- Confirmation dialog on sign-out, clearing both Firebase and Google sessions

**Task Management**
- Real-time task synchronization scoped per user (`uid`) via Cloud Firestore streams
- Full CRUD workflow: create, view, edit, toggle completion, and delete with confirmation dialogs
- Status filtering bar (**All**, **Pending**, **Completed**) with live task counts
- Priority levels (**High**, **Medium**, **Low**) with dedicated chip and segmented selectors
- Due date picker, title character limits, form validation, and reset support on edits
- Course bucket tagging (`CS 421`, `CS 301`, `MATH 201`, `ENG 102`) in the edit workflow

**Notifications & Navigation**
- Firebase Cloud Messaging (FCM) handling for foreground, background, and terminated states
- Instant and scheduled local notifications via `flutter_local_notifications` and `timezone`
- Local notification confirmation triggered when a new task is created
- Device FCM token persistence under `users/{uid}` in Firestore using merge writes
- Payload-driven deep navigation via a global `AppNavigator.navigatorKey`

---

## Architecture

The project uses a **feature-first layout** separating shared infrastructure (`lib/common/`) from domain modules (`lib/features/`). App-level initialization is centralized in `Global.init()` before mounting the widget tree.

```mermaid
flowchart LR
    UI["Views & Widgets"] --> BLoC["Auth BLoC"]
    UI --> FormCtrl["TaskFormController"]
    BLoC --> AuthSvc["FirebaseAuthService"]
    FormCtrl --> TaskCtrl["TaskController"]
    AuthSvc --> FBAuth["Firebase Auth"]
    TaskCtrl --> Firestore["Cloud Firestore"]
    FCM["FCM / Local Notifications"] --> Nav["AppNavigator"]
    Nav --> UI
```

### Data Model

| Collection | Document ID | Fields |
| :--- | :--- | :--- |
| `tasks` | Auto-generated | `uid` (string), `title` (string), `description` (string), `priority` (`high` \| `medium` \| `low`), `dueDate` (Timestamp), `createdAt` (Timestamp), `isCompleted` (bool), `course` (string, nullable) |
| `users` | Auth `uid` | `fcmToken` (string), `lastUpdated` (Timestamp) |

---

## Tech Stack

| Category | Packages / Tools |
| :--- | :--- |
| Framework | Flutter 3.x (Dart `^3.13.0`) |
| State Management | `flutter_bloc` `^9.1.1` |
| Authentication | `firebase_auth` `^6.7.0`, `google_sign_in` `^7.2.0` |
| Database & Analytics | `cloud_firestore` `^6.10.0`, `firebase_core` `^4.15.0`, `firebase_analytics` `^12.6.0` |
| Notifications | `firebase_messaging` `^16.7.0`, `flutter_local_notifications` `^22.3.1`, `timezone` `^0.11.1` |
| UI & Utilities | `flutter_screenutil` `^5.9.3`, `shimmer` `^4.0.0`, `flutter_spinkit` `^5.2.2`, `fluttertoast` `^10.0.2`, `intl` `^0.20.3` |
| Linting | `flutter_lints` `^6.0.0` |

---

## Project Structure

```text
lib/
├── main.dart                     # Entry point, ScreenUtil & MultiBlocProvider setup
├── global.dart                   # Initializes Firebase, Google Sign-In, local & push notifications
├── splash_screen.dart            # Animated splash with auth state redirect
├── firebase_options.dart         # Generated by FlutterFire CLI (gitignored)
├── common/
│   ├── routes/                   # Global navigator key & payload routing
│   ├── service/                  # Local notifications, FCM push handling & token sync
│   ├── value/                    # Shared color tokens
│   └── widget/                   # Reusable icons, titles, and toast helpers
└── features/
    ├── auth/
    │   ├── service/              # Firebase Auth & Google Sign-In service
    │   ├── sign_in/              # Sign-in screen and BLoC (events, states, bloc)
    │   └── sign_up/              # Sign-up screen and BLoC (events, states, bloc)
    └── task/
        ├── constants/            # Colors, priority styles, course bucket options
        ├── controller/           # Firestore TaskController & TaskFormController
        ├── model/                # Task entity and TaskPriority enum
        ├── view/                 # TaskListScreen, AddTaskScreen, EditTaskScreen
        └── widgets/              # TaskCard, TaskHeader, TaskFilterBar
            └── form/             # Modular form fields, selectors, switches & actions
```

---

## Getting Started

### Prerequisites

- **Flutter SDK** compatible with Dart `^3.13.0`
- **Java 17** (required for Android builds with core library desugaring enabled)
- **Firebase CLI** and **FlutterFire CLI** (`dart pub global activate flutterfire_cli`)
- A Firebase project with **Authentication** (Email/Password & Google), **Cloud Firestore**, **Cloud Messaging**, and **Analytics** enabled

### Installation

1. **Clone the repository**

   ```bash
   git clone <repository-url>
   cd task_manager_firebase_assignment
   ```

2. **Install dependencies**

   ```bash
   flutter pub get
   ```

3. **Configure Firebase**

   `lib/firebase_options.dart` is excluded from version control. Generate it for your Firebase project:

   ```bash
   flutterfire configure
   ```

   - **Android:** Ensure `android/app/google-services.json` is in place and add your debug/release SHA-1 fingerprint in the Firebase Console for Google Sign-In. Core library desugaring (`desugar_jdk_libs:2.1.4`) is preconfigured in `android/app/build.gradle.kts` for local notifications.
   - **iOS:** Ensure `ios/Runner/GoogleService-Info.plist` is added and push notification capabilities are enabled in Xcode.

4. **Verify static analysis**

   ```bash
   flutter analyze
   ```

5. **Run the application**

   ```bash
   flutter run
   ```

---

## Security Notes

- Keep `lib/firebase_options.dart` and platform secret files out of public commits where required by your environment.
- Configure **Firestore Security Rules** so users can only read and write their own `tasks` documents (`request.auth.uid == resource.data.uid`) and their own `users/{uid}` token document.

---

## License

This project is released for educational and portfolio purposes. Update this section with your preferred license (e.g., [MIT](LICENSE)) before public distribution.
