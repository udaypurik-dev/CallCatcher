# CallCatcher 🎙️📱

<p align="center">
  <img src="Logo.jpg" width="180" alt="CallCatcher Logo"/>
</p>

<p align="center">
  <b>Record your screen & microphone audio during VoIP calls — with one tap.</b>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Platform-Android-3DDC84?logo=android&logoColor=white" alt="Android"/>
  <img src="https://img.shields.io/badge/Language-Kotlin-7F52FF?logo=kotlin&logoColor=white" alt="Kotlin"/>
  <img src="https://img.shields.io/badge/UI-Jetpack%20Compose-4285F4?logo=jetpackcompose&logoColor=white" alt="Compose"/>
  <img src="https://img.shields.io/badge/Min%20SDK-26%20(Oreo)-brightgreen" alt="Min SDK"/>
  <img src="https://img.shields.io/badge/Target%20SDK-34%20(Android%2014)-blue" alt="Target SDK"/>
  <img src="https://img.shields.io/badge/License-MIT-yellow" alt="License"/>
</p>

---

## ✨ Features

- **🔴 One-Tap Recording** — Start/stop with a single tap from the floating button overlay
- **🖥️ Screen Capture** — Records your screen at **1080p @ 30fps** using the MediaProjection API
- **🎤 Microphone Audio** — Captures audio via MIC source (use speakerphone for best results)
- **🫧 Floating Overlay Button** — Always-on-top draggable FAB with pulse animation (uses `SYSTEM_ALERT_WINDOW`)
- **⚡ Foreground Service** — Persistent notification keeps recording alive even when switching apps
- **📂 Dashboard** — Beautiful dark-themed Compose UI to browse, play, and manage saved `.mp4` recordings
- **🗑️ Recording Management** — Play recordings with any video player, delete with confirmation
- **🎨 Premium Dark UI** — Neon green accent theme inspired by the app logo

## 📸 How It Works

1. **Open CallCatcher** → Grant permissions (mic, overlay, notifications)
2. **Tap "Start Recording"** → Approve the screen capture consent dialog
3. **Switch to WhatsApp** (or any VoIP app) → The floating green button stays on top
4. **Enable speakerphone** on your call for best audio capture
5. **Tap the floating button** to stop → Recording saved as `.mp4`
6. **View & play** recordings from the CallCatcher dashboard

## 🏗️ Architecture

```
com.callcatcher.app/
├── MainActivity.kt              # Permission orchestration & Compose host
├── service/
│   ├── RecordingService.kt      # Foreground service (MediaProjection + MediaRecorder)
│   └── RecordingState.kt        # Singleton StateFlow for service↔UI state
├── overlay/
│   └── FloatingButtonManager.kt # Draggable Compose FAB overlay
├── ui/
│   ├── DashboardScreen.kt       # Main dashboard with timer & recordings list
│   ├── RecordingsViewModel.kt   # Recording list state management
│   └── theme/
│       ├── Theme.kt             # Material3 dark theme
│       └── Color.kt             # Neon green + dark color palette
└── util/
    ├── PermissionUtils.kt       # Runtime permission helpers
    └── StorageUtils.kt          # File storage & MediaStore operations
```

## 🛡️ Permissions

| Permission | Why It's Needed |
|---|---|
| `RECORD_AUDIO` | Capture microphone audio during calls |
| `SYSTEM_ALERT_WINDOW` | Show floating record button over other apps |
| `FOREGROUND_SERVICE` | Keep recording alive in the background |
| `FOREGROUND_SERVICE_MEDIA_PROJECTION` | Required by Android 14 for screen capture services |
| `POST_NOTIFICATIONS` | Show recording-in-progress notification (Android 13+) |
| `WRITE_EXTERNAL_STORAGE` | Save recordings (Android 9 and below only) |
| `READ_MEDIA_VIDEO` | Access saved recordings (Android 13+) |

## 🔧 Tech Stack

| Component | Technology |
|---|---|
| Language | Kotlin 2.0.0 |
| UI Framework | Jetpack Compose (BOM 2024.06.00) |
| Design System | Material3 |
| Screen Capture | MediaProjection API |
| Audio/Video Recording | MediaRecorder (MIC + SURFACE) |
| Overlay | WindowManager + ComposeView |
| Image Loading | Coil 2.6.0 |
| Build System | Gradle 8.7 + AGP 8.5.0 |
| Min SDK | 26 (Android 8.0 Oreo) |
| Target SDK | 34 (Android 14) |

## 📦 Build & Install

### Prerequisites
- Android Studio Hedgehog (2023.1.1) or newer
- JDK 17+
- Android SDK with API 34

### Steps
```bash
# Clone the repository
git clone https://github.com/YOUR_USERNAME/CallCatcher.git
cd CallCatcher

# Build debug APK
./gradlew assembleDebug

# APK will be at: app/build/outputs/apk/debug/app-debug.apk
```

Or open the project in Android Studio and click **Run ▶️**.

## ⚠️ Important Notes

> **Audio Limitation**: Modern Android (9+) restricts the `VOICE_CALL` audio source. CallCatcher records via **MIC**, which captures your voice and speakerphone output. **It cannot capture the remote party's audio through the earpiece.** For best results, always use speakerphone mode during calls.

> **Android 14+**: Requires fresh user consent for each MediaProjection session. The recording token cannot be persisted across sessions.

> **Sideloading Only**: This app is designed for personal use. Publishing to the Play Store requires additional compliance with Google's foreground service policies.

## 📄 License

```
MIT License

Copyright (c) 2026 CallCatcher

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

---

<p align="center">
  Made with ❤️ and Kotlin
</p>
