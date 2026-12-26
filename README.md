# Noor Player — Android Media Player 🎬

> **In 30 seconds:** an offline-first Android media player (Kotlin · Jetpack Compose · Media3/ExoPlayer · Room) with gesture controls, multi-audio, subtitles, a private vault and an equalizer.
> **Download:** [latest release APK](https://github.com/tahadeab/noor-player/releases/latest) · **Inspiration:** classic MX Player UX, fully original code and branding (not affiliated with MX Player).

[![Release](https://img.shields.io/github/v/release/tahadeab/noor-player?style=flat&logo=github)](https://github.com/tahadeab/noor-player/releases/latest)

[![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?style=flat&logo=kotlin&logoColor=white)](https://kotlinlang.org)
[![Jetpack Compose](https://img.shields.io/badge/Jetpack%20Compose-4285F4?style=flat&logo=jetpackcompose&logoColor=white)](https://developer.android.com/jetpack/compose)
[![Android](https://img.shields.io/badge/Android-API%2024%2B-3DDC84?style=flat&logo=android&logoColor=white)](https://developer.android.com)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![CI](https://github.com/tahadeab/noor-player/actions/workflows/android-ci.yml/badge.svg)](https://github.com/tahadeab/noor-player/actions/workflows/android-ci.yml)
[![Release APK](https://github.com/tahadeab/noor-player/actions/workflows/release-apk.yml/badge.svg)](https://github.com/tahadeab/noor-player/actions/workflows/release-apk.yml)

A feature-rich offline-first **Android media player** built with **Kotlin**, **Jetpack Compose**, **Media3 (ExoPlayer)** and **Room**.

It plays local videos and audio, supports network streams, subtitles, gesture controls, a private vault and an audio equalizer — all in a modern Material 3 interface.

---

## ✨ Features

### Playback
- 🎞️ Video playback with **Media3 ExoPlayer** (hardware-accelerated decoders)
- 🎵 Dedicated audio player screen with **equalizer**
- 🌐 Network streaming via a URL dialog (`NetworkStreamDialog`)
- 🎚️ Playback speed control (bottom sheet)
- 🎧 Multi-audio track and subtitle selector
- 💬 Subtitle rendering overlay
- ✂️ Built-in video trimmer dialog
- ℹ️ Video info dialog

### Gesture controls
- Brightness, volume and seek gestures with a live **Gesture HUD overlay**

### Library & organization
- 📂 Local folders and all-videos screens
- 🔐 **Private vault** for hidden media
- 🌐 Online streams list
- 🧭 Bottom navigation: Videos · Folders · Streams · Vault · Settings

### Persistence
- 💾 **Room** database for media items, vault entries and playback state
- 🧩 MVVM architecture with `MXPlayerViewModel`, repository layer and coroutines/Flow

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| Language | Kotlin |
| UI | Jetpack Compose + Material 3, Navigation Compose |
| Media | AndroidX Media3 (ExoPlayer, UI, Common) |
| Local DB | Room (KSP) |
| Images | Coil Compose |
| Networking | Retrofit · OkHttp · Moshi |
| Optional AI | Firebase AI / Gemini (via `.env`) |
| Build | Gradle Kotlin DSL, Version Catalog (`gradle/libs.versions.toml`) |
| Testing | JUnit · Robolectric · Roborazzi · Compose UI Test |

---

## 📁 Project Structure

```
app/src/main/java/com/example/
├── MainActivity.kt
├── data/
│   ├── db/            # Room database, DAO and entities
│   ├── model/         # MediaModels
│   └── repository/    # MediaRepository
├── ui/
│   ├── components/    # Player overlays, sheets, dialogs, HUD
│   ├── screens/       # Video, audio, folders, streams, vault, settings
│   ├── theme/         # Material 3 colors and typography
│   └── viewmodel/     # MXPlayerViewModel
```

---

## 🚀 Getting Started

### Prerequisites
- Android Studio (latest stable)
- JDK 17+
- Android SDK **compileSdk 36**, **minSdk 24**

### Build & run

```bash
git clone https://github.com/tahadeab/noor-player.git
cd noor-player
./gradlew assembleDebug
```

Or open the project in Android Studio and press **Run**.

### Optional configuration

Copy `.env.example` to `.env` if you want to enable Gemini AI features:

```env
GEMINI_API_KEY=YOUR_GEMINI_API_KEY
```

The key is injected at build time through the Secrets Gradle Plugin and is not committed.

---

## 📱 Permissions

| Permission | Purpose |
|---|---|
| `INTERNET` | Network streaming |
| `READ_MEDIA_VIDEO` / `READ_MEDIA_AUDIO` | Access local media (Android 13+) |
| `READ_EXTERNAL_STORAGE` (≤ API 32) | Access local media on older versions |
| `FOREGROUND_SERVICE_MEDIA_PLAYBACK` | Background playback |

---

## 📄 License

This project is licensed under the **MIT License** — see [LICENSE](LICENSE).

**Author:** Taha Dhiab · [github.com/tahadeab-ai](https://github.com/tahadeab-ai)
