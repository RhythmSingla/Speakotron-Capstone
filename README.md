# Speakotron

A cross-platform Flutter mobile application combining **real-time speech-to-text multilingual translation**, **HD audio/video calling**, and **instant messaging** in a single unified interface.

> **Project Context:** Developed as a final-year B.E. Computer Engineering capstone team project. This repository is maintained to showcase the application architecture and my engineering contributions.

---

## My Role & Contributions

* **Team Project Attribution:** Built collaboratively with [Teammate Names] as part of our undergraduate capstone project.
* **Key Modules Owned:**
  * *[Edit this list to highlight your exact modules — e.g.:]*
  * Built the real-time conversational speech-to-text and translation pipeline (`ConversationPage`, `TranslateProvider`, and custom directional speech UI components).
  * Integrated Agora RTC Engine for 1-on-1 video and voice calling alongside incoming call signaling (`CallScreen`, `VoiceCallScreen`, `PickupLayout`).
  * Implemented Firebase Authentication (Google Sign-In), Cloud Firestore real-time messaging, media uploads, and user presence tracking.
  * Designed the abstracted local call-log storage layer (`LogRepository`) supporting both Hive and SQLite persistence.

---

## Key Features

* **Live Conversational Translator:** Dual-speaker turn-based speech recognition (`speech_to_text`) paired with real-time language translation (`translator`) for face-to-face multilingual conversations.
* **HD Video & Voice Calling:** Low-latency 1-on-1 audio and video calls powered by Agora RTC Engine, featuring real-time Firestore call signaling, incoming call pickup screens, mic mute, and camera controls.
* **Real-Time Instant Messaging:** One-on-one chat backed by Cloud Firestore with image sharing (`firebase_storage`), cached network images, emoji picker support, live online/offline status indicators, and Firebase Cloud Messaging (FCM) push notifications.
* **Offline Call Logs:** Local call history tracking (`LogScreen`) built with a repository pattern supporting both **Hive** (NoSQL) and **SQLite** (`sqflite`) storage backends.
* **Authentication & User Search:** Secure Google Sign-In onboarding via Firebase Auth with instant user discovery by username or email.

---

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Framework & Language** | Flutter, Dart |
| **State Management** | Provider (`UserProvider`, `TranslateProvider`, `ImageUploadProvider`) |
| **Backend & Cloud Services** | Firebase Auth, Google Sign-In, Cloud Firestore, Firebase Storage, Firebase Cloud Messaging (FCM) |
| **Real-Time Audio / Video** | Agora RTC Engine (`agora_rtc_engine`) |
| **Speech & Translation**