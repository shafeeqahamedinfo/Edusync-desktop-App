# EduSync Desktop & Android App

Native desktop (**Electron**) and mobile (**Android WebView**) wrappers for the **EduSync** academic web platform (`https://edusyncacademic.xo.je`).

Both applications provide a dedicated native shell around the EduSync PHP web app with host-scoped permissions, external link handling, and platform-specific integrations.

---

## Repository Structure

```text
Edusync-desktop-App/
├── EduSync-Desktop-Electron-Project/   # Windows & Linux desktop app (Electron)
│   ├── assets/                         # App icons (icon.ico, icon.png, edusync-icon.svg)
│   ├── src/
│   │   ├── main.js                     # Electron main process, window, IPC & permissions
│   │   └── preload.js                  # Context-isolated bridge (window.eduSyncDesktop)
│   ├── package.json                    # Scripts & electron-builder configuration
│   └── README.md                       # Desktop-specific notes
│
├── EduSync-Android-WebView-Project/    # Android app (Kotlin + WebView)
│   ├── app/
│   │   ├── build.gradle.kts            # App module config (minSdk 24, targetSdk 35)
│   │   └── src/main/
│   │       ├── AndroidManifest.xml     # Permissions & MainActivity declaration
│   │       └── java/com/edusync/app/
│   │           └── MainActivity.kt     # WebView setup, file chooser & runtime permissions
│   ├── build.gradle.kts                # Root Gradle build file
│   ├── settings.gradle.kts
│   └── README.md                       # Android-specific notes
│
├── .gitignore
└── README.md
```

---

## 1. EduSync Desktop (Electron)

Wraps EduSync in a native Windows/Linux desktop window (`1366×900`, minimum `900×650`) built with **Electron** (`^33.2.1`) and packaged with **electron-builder** (`^25.1.8`).

### Key Features
- **Native Fullscreen API (`window.eduSyncDesktop`)**: Exposed safely via `src/preload.js` using `contextBridge`, allowing live classrooms to enter/exit native fullscreen (`isActive()`, `setActive(enabled)`, `onChange(callback)`), including over HTTP.
- **Strict Host Isolation**: Only `edusyncacademic.xo.je` (`http:` / `https:`) loads inside the app window. External links and new-window requests are automatically opened in the user's default browser.
- **Host-Scoped Permissions**: `geolocation` and `media` (camera/microphone) permissions are granted exclusively to `edusyncacademic.xo.je`.
- **Connection Retry Dialog**: Displays a native warning dialog with a **Retry** option if the main frame fails to load.
- **Hardened WebPreferences**: `contextIsolation: true`, `nodeIntegration: false`, `sandbox: true`, `webSecurity: true`.

### Requirements
- **Node.js** 20 LTS or newer
- **npm**
- Internet access to `https://edusyncacademic.xo.je`

### Run Locally
```bash
cd EduSync-Desktop-Electron-Project
npm install
npm start
```

### Build Installers
Build each target on its native OS for the best results (configured for `x64`):

- **Windows (NSIS Installer)** — outputs `release/EduSync Setup 1.0.0.exe`:
  ```bash
  npm run dist:win
  ```
- **Linux (AppImage & `.deb`)** — outputs to `release/`:
  ```bash
  npm run dist:linux
  ```

### Changing the Server URL (Desktop)
Update `START_URL` and `ALLOWED_HOST` in `EduSync-Desktop-Electron-Project/src/main.js`, then restart or rebuild.

---

## 2. EduSync Android (WebView)

Native Android Kotlin shell wrapping `https://edusyncacademic.xo.je/` in a configured `WebView`.

### App Configuration
- **Application ID**: `com.edusync.app`
- **Language**: Kotlin (JVM target 17)
- **Minimum SDK**: API 24 (Android 7.0)
- **Target / Compile SDK**: API 35
- **Version**: `1.0` (`versionCode = 1`)

### Key Features
- **WebView Capabilities**: JavaScript, DOM storage, and database storage enabled; responsive viewport support; state preservation across configuration changes.
- **Navigation & Insets**: Hardware/gesture back-button navigation through WebView history and proper system bar / IME window inset handling.
- **File Upload Support**: Handles HTML `<input type="file">` with single and multi-file selection.
- **Host-Scoped Runtime Permissions**:
  - **Location** (`ACCESS_FINE_LOCATION`, `ACCESS_COARSE_LOCATION`) prompted at runtime for `edusyncacademic.xo.je`.
  - **Camera / Audio** (`CAMERA`, `RECORD_AUDIO`) handled via `onPermissionRequest` for `edusyncacademic.xo.je`.
- **External Link Routing**: Links outside `edusyncacademic.xo.je` are opened in the device's default browser.

### Requirements
- **Android Studio** (current stable)
- **Android SDK Platform 35**
- **JDK 17**

### Build & Run
1. Open `EduSync-Android-WebView-Project/` in Android Studio.
2. Wait for Gradle sync to complete.
3. Run on an emulator or physical device, or build an APK via **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
   - Debug APK output: `app/build/outputs/apk/debug/app-debug.apk`
4. To create a signed release APK, use **Build > Generate Signed Bundle / APK**, select **APK**, configure your keystore, and choose the `release` variant.

### Changing the Server URL (Android)
Update `START_URL` and `ALLOWED_HOST` in `EduSync-Android-WebView-Project/app/src/main/java/com/edusync/app/MainActivity.kt`, then rebuild.

---

## Security & Notes

- Both apps are **native wrappers** around the EduSync PHP web application—they require network connectivity to `https://edusyncacademic.xo.je`.
- Client-side geolocation or media permissions do not replace server-side verification; attendance, session, and coordinate/radius checks should always be enforced on the PHP backend.
- Android's `AndroidManifest.xml` sets `android:allowBackup="false"` and `android:usesCleartextTraffic="true"` (to support local/HTTP testing if needed).

---

## Troubleshooting

- **Unable to connect**: Verify internet access and ensure no firewall, proxy, or VPN is blocking `edusyncacademic.xo.je`.
- **Domain changed**: Update `START_URL` and `ALLOWED_HOST` in both `EduSync-Desktop-Electron-Project/src/main.js` and `EduSync-Android-WebView-Project/app/src/main/java/com/edusync/app/MainActivity.kt`, then rebuild the respective packages.
