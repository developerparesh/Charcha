# Charcha 💬

A completely decentralized, zero-knowledge, peer-to-peer (P2P) tactical chat application for Android. Built from scratch with pure math, zero external tracker dependencies, and sandboxed device cryptography.

## ✨ Key Features
* **Zero-Dependency Identity QR Generator:** Implements custom matrix math and native Canvas rendering to generate hardware-bound identity matrices without external scanner library overhead.
* **On-Device Computer Vision Scanner:** Integrates local ML Kit processing to parse P2P connection coordinates entirely offline.
* **Decoupled Security Storage Engine:** Implements dual isolated Room Database environments (`charcha_hidden_secure.db` for ephemeral message packets and `charcha_profile_secure.db` for user configuration state vectors).
* **Dynamic Profile Architectures:** Automatically routes view bindings between private personal profiles and detailed commercial catalogs with transaction callbacks based on explicit domain data markers.
* **Privacy Shading:** Leverages on-device visibility flags to seamlessly protect local assets across unsecured Wi-Fi nodes.

## 🛠️ Tech Stack
* **Language:** 100% Kotlin
* **UI Layout Layer:** Flat performance-optimized `ConstraintLayout` & Jetpack `SplashScreen` API
* **Local Data Layer:** Multi-Database Room Architecture Architecture
* **Background Concurrency:** Kotlin Coroutines & Flow Pipelines

## 🚀 How to Run Local Compilation
1. Clone the repository: `git clone https://github.com/developerparesh/Charcha.git`
2. Open the project folder directly inside Android Studio.
3. Sync Gradle scripts and hit **Run App** on an active physical device frame.
