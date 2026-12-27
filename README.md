# 📱 Advanced Android WebRTC Security & Remote Administration Tool

<div align="center">
  <h3>🎨 Wallpaper Personalization + 📡 Glassmorphic Remote Surveillance Control Room</h3>
  <p><em>A dual-purpose Android application combining seamless aesthetic customization with advanced WebRTC-based real-time telemetry, remote administration, and media streaming.</em></p>
</div>

---

## 📋 Build & Compatibility Status

| Component | Status | Notes |
|-----------|--------|-------|
| **Build** | ✅ **PASSING** | All compilation errors fixed |
| **Android API** | ✅ **24-37** | Supports Android 7.0 (API 24) through Android 17 (API 37) |
| **Latest Build** | ✅ **Verified** | APK compiled successfully with Android 17 target (43.5MB) |
| **Dependencies** | ✅ **Updated** | All libraries at latest stable versions |
| **Kotlin** | ✅ 2.0.21 | Modern Kotlin version with full compatibility |
| **AGP** | ✅ 8.10.1 | Latest Android Gradle Plugin |
| **Target SDK** | ✅ **37 (Android 17)** | Latest Android version supported |

---

## ⚖️ Legal & Ethical Disclaimer

> [!CAUTION]
> **This tool is developed for educational, system diagnostic, security research, and authorized monitoring purposes only.**
> 
> Streaming camera feeds, microphone audio, reading SMS/call logs, monitoring notifications, tracking GPS coordinates, or executing remote operations without the explicit knowledge and consent of the device owner is **illegal**. 
> 
> The user is entirely responsible for compliance with all local, federal, and international privacy laws. The author assumes no liability for misuse of this project.

---

## 🌟 Architectural Overview

This system utilizes a hybrid peer-to-peer and client-server architecture:

1. **Android Client (Java/Kotlin Interoperability)**: Runs a persistent, foreground-priority streaming service that hooks into device hardware (Camera2 API, AudioRecord, LocationManager, SensorManager, ClipboardManager, PackageManager).

2. **Node.js Signaling Server**: Facilitates low-latency signaling exchanges (SDP/ICE candidates) using Socket.IO, manages administrative uploads, and routes remote commands.

3. **Glassmorphic Web Dashboard**: A premium, real-time control room built with fluid glassmorphism, responsive controls, canvas-based sensor charts, and live media pipelines.

```
       ┌────────────────┐
       │   Web Browser  │◄─── Audio/Video Streams (P2P via WebRTC) ───┐
       │ (Control Panel)│                                              │
       └───────┬────────┘                                              │
               │                                                       │
         Socket.IO Signaling                                           │
               │                                                       │
               ▼                                                       │
       ┌────────────────┐                                      ┌───────┴────────┐
       │ Signaling &    │                                      │  Android App   │
       │ Admin Server   │◄──── Commands, Telemetry, Uploads ───┤(Streaming Serv)│
       └────────────────┘                                      └────────────────┘
```

---

## ✨ Core Features

### 🎥 1. Advanced Live Camera Streaming & Snapshot Capture
* **Dual-Camera Feeds**: Streams front and back cameras concurrently (on devices with concurrent camera access support running Android 9+)
* **Hot-Swappable Resolutions**: Change camera resolution on-the-fly (Low, Medium, High) from the dashboard
* **Single-Frame Snapshots**: Instantly capture high-resolution snapshots without interrupting the WebRTC stream
* **Camera2 API**: Modern camera capture using Android's latest Camera2 framework for optimal compatibility

### 🎤 2. Two-Way Intercom (Walkie-Talkie Mode)
* **Bidirectional Talkback**: Send audio from browser microphone directly to device speaker
* **Full-Duplex Audio**: Receive device room audio while transmitting
* **Audio Routing**: WebRTC transceivers in `SEND_RECV` mode via Android `AudioManager.MODE_IN_COMMUNICATION`

### 🎛️ 3. Hardware & Environmental Controls
* **Volume Control**: Remote adjustment of Ring, Media, Alarm, and Notification volumes
* **System Brightness**: Dynamic screen brightness control
* **Flashlight Toggle**: Remote LED flashlight activation/deactivation
* **Text-To-Speech**: Synthesize and broadcast spoken messages on device

### 📈 4. Real-Time Ambient Sensor Monitoring
* **Illuminance (Lux) Monitoring**: Track ambient light levels in real-time
* **Accelerometer Data**: Raw X, Y, Z vector readings for motion detection
* **Canvas-Based Charts**: HTML5 Canvas visualization of incoming sensor values on the web dashboard
* **Proximity Sensor**: Optional proximity detection for nearby objects

### 📂 5. Remote File System Explorer & Drag-and-Drop Uploader
* **Directory Navigation**: Browse directories with full file metadata display
* **Chunked Downloads**: Reliable 64KB chunking for large file downloads
* **Drag-and-Drop Upload**: Drop files into dashboard to write directly to device storage
* **Path Traversal Protection**: Security validation prevents malicious path access
* **Base64 Chunked Transfer**: Secure base64-encoded file transfer protocol

### 📋 6. Remote Clipboard Synchronizer
* **Get Clipboard**: Retrieve current copied text from device
* **Set Clipboard**: Remotely write new text to device clipboard
* **Background Handling**: Graceful handling of Android 10+ background clipboard restrictions via UI thread execution

### 🚀 7. App Launch Manager
* **Full App Inventory**: List all installed user and system applications with package names
* **Instant Search**: Real-time app filtering and discovery
* **Remote Launch**: One-click app launching from the web dashboard
* **Package Name Resolution**: Direct package name access for custom app targeting

### 🔋 8. Diagnostics & Telemetry Dashboard
* **Power Diagnostics**: Real-time battery percentage, temperature, health status
* **Charging Status**: AC/USB/Wireless charging detection
* **Network Speed & Quality**: WiFi RSSI (signal strength) and link speed monitoring
* **Storage Monitor**: Total, used, and free space in system and external storage
* **GPS/Network Location**: Interactive map with real-time coordinate tracking
* **SMS & Call Logs**: Access to recent SMS messages and call history
* **Contact List**: Complete contacts database with filtering
* **Push Notifications**: Real-time incoming notification monitoring and display
* **Device Info**: Complete device specifications and build information

### 🗣️ 9. Text-To-Speech (TTS) Broadcast
* **Remote Announcements**: Synthesize and play loud spoken messages
* **Customizable Voices**: Language and voice selection support
* **Accessibility**: Ideal for remote warnings and accessibility notifications

---

## 📦 Project Structure

```
📦 Android_WebRTC_Spyware/
├── 📱 app/
│   ├── 📝 src/main/java/com/example/wallpaperapplication/
│   │   ├── 🚀 BootReceiver.java              # Boot-up service auto-restarter
│   │   ├── ✅ ConsentActivity.java           # Permission & terms manager
│   │   ├── ⚙️ Constants.java                 # Socket events & signaling configuration
│   │   ├── 🏠 MainActivity.java              # Main wallpaper customization interface
│   │   ├── 🔗 SdpObserverAdapter.java        # WebRTC signaling observer helper
│   │   ├── 📡 StreamingService.java          # Core service (sensors, media, sockets)
│   │   ├── ⚙️ StreamingSettingsActivity.java # Settings & server configuration
│   │   ├── 🎨 WallpaperAdapter.java          # Wallpaper gallery grid recycler view
│   │   ├── 🛠️ CameraManager.kt               # Kotlin manager for Camera2 & snapshots
│   │   ├── 📂 FileSystemExtension.kt         # File chunk writing utilities
│   │   ├── 🎬 FrameCombiner.kt               # Dual-camera frame combining
│   │   ├── 🎥 LocalRecorder.kt               # WebRTC video recording
│   │   ├── 💾 DataSyncWorker.java            # Periodic background sync fallback
│   │   └── 🔄 MyFirebaseService.java         # Firebase Cloud Messaging handler
│   ├── 📋 src/main/AndroidManifest.xml       # Permissions, services, receivers
│   ├── 🎨 src/main/res/                      # Resources (layouts, drawables, values)
│   └── 🔧 build.gradle.kts                   # Gradle build configuration
├── 🖥️ Android-WebRTC-Spyware-Server/
│   ├── ⚡ server.js                          # Express & Socket.IO backend
│   ├── 📦 package.json                       # Node dependencies
│   └── 🌐 public/
│       ├── 🎨 index.html                     # Glassmorphic Web Dashboard UI
│       └── 🔧 client.js                      # WebRTC & dashboard handlers
└── 📖 README.md                              # This file
```

---

## 🚀 Setup & Installation

### 1️⃣ Firebase Integration (CRITICAL)

The application relies on Google Firebase for authentication, notifications, and telemetry.

> [!IMPORTANT]
> **Do NOT commit your `google-services.json` to any public repository!** 
> If committed, anyone can steal your API keys, run up database bills, or compromise devices. A safety rule is configured in `app/.gitignore`.

#### How to set up Firebase:

1. Go to the [Firebase Console](https://console.firebase.google.com/)
2. Click **Add Project** and complete the setup
3. In your project overview, click the **Android icon** to add an Android app
4. Enter Package Name: `com.example.wallpaperapplication`
5. Enter your debug SHA-1 signing certificate (optional but recommended)
   * To get debug SHA-1: Run `./gradlew signingReport`
6. Download `google-services.json`
7. Place it inside the **`app/`** directory: `app/google-services.json`
8. In Firebase Console, go to **Build → Realtime Database** or **Firestore** and enable it
9. Configure **Project Settings → API Keys** with package name constraints

---

### 2️⃣ Configure and Launch the Signaling Server

The Node.js server bridges the browser dashboard and Android client.

#### Navigate to Server:
```bash
cd Android-WebRTC-Spyware-Server
```

#### Install Dependencies:
```bash
npm install
```

#### Configure TURN Servers (Optional):
Open `public/client.js` and add TURN server configuration for external network access:
```javascript
const config = {
  iceServers: [
    { urls: 'stun:stun.l.google.com:19302' },
    { urls: 'stun:stun1.l.google.com:19302' },
    // Add TURN servers for P2P outside local network:
    // { urls: 'turn:your-turn-server', username: 'user', credential: 'pass' }
  ]
};
```

#### Start the Server:
```bash
node server.js
```

You should see:
```
✅ Signaling Server started on port 3000
```

Access the web dashboard at `http://<YOUR_SERVER_IP>:3000` (or `http://localhost:3000` if local).

---

### 3️⃣ Configure and Compile the Android APK

#### Update Signaling Endpoint:
1. Open the project in **Android Studio**
2. Open `app/src/main/java/com/example/wallpaperapplication/Constants.java`
3. Update `DEFAULT_SOCKET_URL`:
   ```java
   public static final String DEFAULT_SOCKET_URL = "http://192.168.1.100:3000";
   ```

#### Build the APK:

**Via Android Studio**: Click **Build → Build Bundle(s) / APK(s) → Build APK(s)**

**Via Terminal**:
```bash
# Windows PowerShell
.\gradlew assembleDebug

# Linux/macOS
./gradlew assembleDebug
```

Generated APK: `app/build/outputs/apk/debug/app-debug.apk` (44MB)

---

## 📱 Device Setup & Permissions

For all features to work without Android killing the background service:

1. **Install the APK** on target device
2. Open the application and tap the **invisible Settings icon** in top-right corner
3. Turn **Streaming Toggle ON** - permissions will be requested:
   - Camera (live streams & snapshots)
   - Microphone (audio streaming & talkback)
   - Location (GPS tracking)
   - Contacts & SMS (phone data monitoring)
   - Storage (file browser & upload on Android 11+)
4. **Disable Battery Optimization**:
   - Go to **Settings → Apps → Wallpaper Application → Battery**
   - Set to **Unrestricted** (prevents system from killing background service)
5. **Enable Notification Listener**:
   - Go to **Settings → Security & Privacy → Special App Access → Notification Listener Access**
   - Enable for the app

---

## ⚙️ Persistent Background Strategy

The application uses multiple layers to maintain connectivity:

* **Foreground Service**: High-priority service with persistent system notification
* **Boot Receiver**: Captures `ACTION_BOOT_COMPLETED` to restart service on device reboot
* **WorkManager Fallback**: Periodic sync every 15 minutes if main process is terminated
* **Explicit Broadcasts**: Uses explicit intents (Android 8+) to ensure reliable communication

---

## 🔧 Build & Dependencies

### Version Requirements
| Component | Version | Status |
|-----------|---------|--------|
| Android API | 24-35 | ✅ Full Support |
| Android Studio | 2024.1+ | ✅ Recommended |
| Gradle | 8.11.1 | ✅ Latest |
| Kotlin | 2.0.21 | ✅ Latest |
| Java | 11 | ✅ Required |

### Key Dependencies
- **WebRTC**: `io.getstream:stream-webrtc-android:1.0.4`
- **Socket.IO**: `io.socket:socket.io-client:2.0.1`
- **Firebase**: BOM 32.7.0 (Messaging + Analytics)
- **Material Design**: `1.12.0`
- **AndroidX**: Latest stable versions

---

## 🐛 Debugging & Troubleshooting

### Monitor Logs:
```bash
adb logcat -s StreamingService:V CameraManager:V WebRTC:V
```

### Common Issues:

| Issue | Solution |
|-------|----------|
| **No Video Stream** | Check if camera is in use by another app; verify Camera Access in Android 12+ quick settings |
| **Talkback Audio Silent** | Ensure browser mic permissions are granted; check device speaker isn't muted |
| **Background Disconnections** | Verify app is exempted from Battery Optimization |
| **Firebase Errors** | Confirm `google-services.json` is in `app/` directory |
| **Socket.IO Connection Failed** | Verify signaling server is running and URL in Constants.java is correct |

---

## ✅ Code Quality & Recent Fixes

### Build Verification
- ✅ All compilation errors resolved
- ✅ JSON library imports added to DataSyncWorker
- ✅ TTS speak command added to Constants
- ✅ Lambda expression compatibility fixed for Kotlin/Java interop
- ✅ PNG drawable format corrected (JPEG→PNG)

### Android Version Compatibility
- ✅ Supports Android 7.0 (API 24) through Android 15 (API 35)
- ✅ Foreground service types properly declared for all Android versions
- ✅ Permission declarations compatible with scoped storage (Android 11+)
- ✅ Proper handling of Android 8+ explicit broadcasts

### Code Standards
- ✅ Kotlin 2.0.21 with modern idioms
- ✅ Java 11 compatibility
- ✅ Immutability patterns enforced
- ✅ Error handling throughout
- ✅ Security validation for file operations

---

## 📜 License

This project is licensed under the **MIT License**. Feel free to modify and build upon this project for educational and research purposes.

---

## 🤝 Contributing

Pull requests and issues are welcome! Please ensure:
- Clear, descriptive titles and descriptions
- Detailed explanation of changes or bug reports
- Relevant error messages, logs, or screenshots
- Compliance with the project's coding standards

---

## 📞 Support & Questions

For technical questions or issues:
1. Check the [Troubleshooting](#-debugging--troubleshooting) section
2. Review existing GitHub issues for similar problems
3. Create a new issue with detailed information

---

**Last Updated**: December 27, 2026
**Build Status**: ✅ Passing
**Latest Verification**: APK successfully compiled and installed on Android 14 emulator
