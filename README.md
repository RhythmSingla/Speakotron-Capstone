# Speakotron

![Flutter](https://img.shields.io/badge/Flutter-Cross--Platform-02569B?logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-2.x-0175C2?logo=dart&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-Auth%20%7C%20Firestore%20%7C%20FCM-FFCA28?logo=firebase&logoColor=black)
![Agora](https://img.shields.io/badge/Agora.io-RTC%20Audio%2FVideo-099DFD)
![License](https://img.shields.io/badge/License-MIT-green)

**Speakotron** is a cross-platform mobile communication application built with Flutter that unifies **real-time multilingual speech-to-text translation**, **low-latency HD audio/video calling**, and **instant messaging** into a single mobile experience.

> **Project Context:** Developed as an undergraduate Computer Engineering capstone team project. This repository is maintained on my profile to showcase the system architecture, codebase structure, and my specific engineering contributions.

---

## Table of Contents

1. [My Role & Contributions](#my-role--contributions)
2. [Core Features](#core-features)
3. [Core Concepts & System Architecture](#core-concepts--system-architecture)
4. [Tech Stack](#tech-stack)
5. [Project Structure](#project-structure)
6. [Complete Setup & Installation Guide](#complete-setup--installation-guide)
7. [License](#license)

---

## My Role & Contributions

* **Team Collaboration:** Built collaboratively with Team as part of our final-year college capstone project.
* **Individual Ownership & Engineering Highlights:**
  * **Conversational Speech & Translation Pipeline:** Engineered the dual-speaker live translation workflow (`ConversationPage` and `TranslateProvider`), integrating device speech recognition (`speech_to_text`), automated turn-taking timers, and real-time language translation (`translator`) with custom directional chat bubble clippers.
  * **Real-Time Audio & Video Calling:** Integrated the Agora RTC Engine (`CallScreen` and `VoiceCallScreen`) alongside a Firestore-backed signaling mechanism (`PickupLayout` and `PickupScreen`) for instant incoming call detection and stream management.
  * **Cloud Backend & Messaging:** Implemented Google Sign-In authentication (`AuthMethods`), real-time 1-on-1 Cloud Firestore messaging (`ChatMethods`), Firebase Storage media uploads, lifecycle-driven online presence tracking, and Firebase Cloud Messaging (FCM) push notifications.
  * **Local Call History Persistence:** Designed an abstracted local storage layer (`LogRepository` + `LogInterface`) supporting interchangeable **Hive** (NoSQL) and **SQLite** (`sqflite`) database backends.

---

## Core Features

* **Face-to-Face Multilingual Conversation Mode:** Interactive split-direction speech translator allowing two speakers in different languages to converse naturally with real-time speech capture and instant text translation.
* **1-on-1 HD Video & Voice Calling:** Real-time audio and video communication powered by Agora RTC with incoming call overlays, ringtone/pickup handling, microphone mute, camera switching, and call duration tracking.
* **Real-Time Instant Messaging:** Live 1-on-1 text and image messaging backed by Cloud Firestore, complete with cached network images, emoji picker integration, custom chat bubbles, and push notifications.
* **Live User Presence & Discovery:** Automatic online/offline/away status indicators synchronized with the mobile app lifecycle, plus instant user search by name or email.
* **Offline Call Logs:** Persistent local call history (`LogScreen`) recording incoming, outgoing, and missed calls per authenticated user.

---

## Core Concepts & System Architecture

Speakotron applies several core mobile software engineering patterns to keep real-time media, cloud synchronization, and local storage decoupled and maintainable:

### 1. Repository Pattern for Dual Local Storage (`Hive` & `SQLite`)
Rather than coupling UI screens directly to a database driver, call logging is abstracted behind a common contract (`lib/resources/local_db/interface/log_interface.dart`).
* `LogRepository` acts as a unified facade that delegates operations to either `HiveMethods` (fast NoSQL box storage) or `SqliteMethods` (structured relational tables via `sqflite`) based on the `isHive` initialization flag.
* Databases are dynamically scoped to the active user's Firebase `uid` upon login (`LogRepository.init(isHive: true, dbName: user.uid)`).

### 2. Firestore Signaling + Agora RTC Media Layer
WebRTC/RTC media engines require an external signaling channel to negotiate sessions before audio/video packets flow.
* **Signaling:** When a caller initiates a call (`CallUtilities`), a call document containing `callerId`, `receiverId`, `channelId`, and call type (audio vs. video) is written to Cloud Firestore.
* **Global Pickup Listener:** `PickupLayout` wraps authenticated screens and listens to a real-time Firestore stream for incoming documents matching the current user's ID, immediately rendering `PickupScreen` when a call arrives.
* **Media Transport:** Once accepted, both clients join the shared `channelId` via `AgoraRtcEngine` with low-bitrate stream optimization parameters configured for mobile networks.

### 3. Turn-Based Speech Recognition & Translation State Machine
The live translator (`ConversationPage`) coordinates hardware microphone access and network translation APIs using `TranslateProvider`:
* Users select two target languages via `LanguageButton` widgets (`Language` model).
* A periodic timer (`_startTimer`) manages active listening windows (`speech_to_text`), automatically toggling `_personTalkingIndex` between Speaker A and Speaker B, passing recognized speech through `GoogleTranslator`, and rendering directional speech bubbles via custom `CustomClipper` paths (`DiscussionLeftClip` and `DiscussionRightClip`).

### 4. Reactive State Management & App Lifecycle Presence
* **Provider Architecture:** `MultiProvider` injects `UserProvider`, `TranslateProvider`, and `ImageUploadProvider` at the root of the widget tree (`main.dart`) so user profiles, upload progress indicators, and selected translation languages stay synchronized across routes.
* **Lifecycle Observer:** `HomeScreen` implements `WidgetsBindingObserver` (`didChangeAppLifecycleState`) to update the user's `UserState` (`Online`, `Offline`, `Waiting`) in Firestore whenever the app enters the foreground, background, or detached state.

---

## Tech Stack

| Category | Technology / Package | Purpose |
| :--- | :--- | :--- |
| **Framework & Language** | Flutter, Dart (`>=2.1.0 <3.0.0`) | Cross-platform Android & iOS mobile application |
| **State Management** | `provider` (`^4.0.3`) | Reactive state propagation across widgets |
| **Authentication** | `firebase_auth`, `google_sign_in` | OAuth 2.0 Google Sign-In & session persistence |
| **Cloud Database & Storage** | `cloud_firestore`, `firebase_storage` | Real-time chat sync, call signaling & image hosting |
| **Push Notifications** | `firebase_messaging`, `flutter_local_notifications` | Device token registration & incoming message alerts |
| **Real-Time Audio/Video** | `agora_rtc_engine` (`^1.0.8`) | Low-latency 1-on-1 voice and video RTC channels |
| **Speech & Translation** | `speech_to_text`, `translator` | On-device voice-to-text capture & multilingual translation |
| **Local Persistence** | `hive`, `sqflite`, `path_provider` | Offline call history storage (NoSQL & SQLite) |
| **UI & Media Utilities** | `cached_network_image`, `image_picker`, `emoji_picker`, `bubble`, `shimmer`, `flutter_svg`, `permission_handler` | Media caching, camera/gallery selection, custom chat UI & runtime permissions |

---

## Project Structure

```text
Speakotron/
├── android/                        # Android native configuration & Gradle files
│   └── app/
│       └── google-services.example.json
├── ios/                            # iOS Runner configuration & Info.plist
├── assets/                         # App logos, SVG icons & speech sound cues
├── lib/
│   ├── configs/                    # Sanitized API configuration templates
│   │   ├── agora_configs.example.dart
│   │   └── firebase_configs.example.dart
│   ├── constants/                  # Firestore collection keys & string constants
│   ├── enum/                       # UserState & ViewState enumerations
│   ├── models/                     # User, Message, Call, Contact, Log & Language models
│   ├── provider/                   # UserProvider, TranslateProvider & ImageUploadProvider
│   ├── resources/                  # Business logic & backend service wrappers
│   │   ├── clips/                  # Custom path clippers for directional speech bubbles
│   │   ├── local_db/               # LogInterface, LogRepository, Hive & SQLite drivers
│   │   ├── auth_methods.dart       # Firebase Auth & Google Sign-In logic
│   │   ├── call_methods.dart       # Firestore call signaling CRUD operations
│   │   ├── chat_methods.dart       # Firestore messaging & contact management
│   │   └── storage_methods.dart    # Firebase Storage image upload handlers
│   ├── screens/                    # Feature screens (Login, Home, Search, Chat, Calls, Translator)
│   ├── utils/                      # Call utilities, runtime permission handlers & theme colors
│   ├── widgets/                    # Reusable AppBars, tiles, loaders & dialog widgets
│   └── main.dart                   # App entry point, MultiProvider setup & auth routing
├── test/                           # Widget tests
└── pubspec.yaml                    # Flutter dependencies and asset declarations
```

---

## Complete Setup & Installation Guide

### 1. Prerequisites & SDK Compatibility Note
* **Flutter / Dart SDK:** This codebase was built targeting **Dart 2 (`>=2.1.0 <3.0.0`, pre-null-safety)**. If you have Flutter 3.x installed globally, use [FVM (Flutter Version Management)](https://fvm.app/) with Flutter `1.22.6` or `2.10.5` to build without migrating legacy plugin versions.
* **IDE:** Android Studio or VS Code with Flutter & Dart extensions.
* **Accounts:** Active [Firebase Console](https://console.firebase.google.com/) and [Agora.io Console](https://console.agora.io/) accounts.

### 2. Clone the Repository & Install Dependencies
```bash
git clone https://github.com/<your-username>/Speakotron.git
cd Speakotron
flutter pub get
```

### 3. Configure Firebase Services
1. Create a new project in the **Firebase Console** and register an Android app using package name `com.example.Speakotron` (add your debug SHA-1 certificate fingerprint to enable Google Sign-In).
2. Enable the following services in your Firebase project:
   * **Authentication:** Enable the **Google** sign-in provider.
   * **Cloud Firestore:** Create a Firestore database (start in test mode for local development).
   * **Storage:** Enable Firebase Storage for chat image attachments.
   * **Cloud Messaging (FCM):** Retrieve your **Server Key** from *Project Settings → Cloud Messaging*.
3. Add your Firebase credentials locally (these files are git-ignored):
   * Download `google-services.json` from Firebase and place it at:
     ```text
     android/app/google-services.json
     ```
     *(You can reference `android/app/google-services.example.json` for the expected structure.)*
   * Copy `lib/configs/firebase_configs.example.dart` to `lib/configs/firebase_configs.dart` and add your FCM key:
     ```dart
     const String SERVER_KEY = "YOUR_FIREBASE_CLOUD_MESSAGING_SERVER_KEY";
     ```

### 4. Configure Agora.io RTC
1. Log in to the **Agora.io Console**, create a new project (select *Testing Mode: APP ID* for tokenless development), and copy your **App ID**.
2. Copy `lib/configs/agora_configs.example.dart` to `lib/configs/agora_configs.dart` and add your App ID:
   ```dart
   const String APP_ID = "YOUR_AGORA_APP_ID";
   ```

### 5. Verify Platform Permissions
Ensure runtime permissions are enabled on your target device/emulator when prompted:
* **Android (`android/app/src/main/AndroidManifest.xml`):** Requires `INTERNET`, `CAMERA`, `RECORD_AUDIO`, `MODIFY_AUDIO_SETTINGS`, `ACCESS_NETWORK_STATE`, and `READ/WRITE_EXTERNAL_STORAGE`.
* **iOS (`ios/Runner/Info.plist`):** Requires `NSCameraUsageDescription`, `NSMicrophoneUsageDescription`, and `NSSpeechRecognitionUsageDescription`.

### 6. Run or Build the Application
* **Run on a connected device or emulator:**
  ```bash
  flutter run
  ```
* **Build release APKs (split by ABI):**
  ```bash
  flutter build apk --split-per-abi
  ```

---
