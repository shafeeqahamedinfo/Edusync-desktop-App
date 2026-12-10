# EduSync Android WebView

Android Studio project that wraps the existing EduSync PHP website in a native Android shell.

- Application ID: `com.edusync.app`
- Language: Kotlin
- Minimum Android: API 24 (Android 7.0)
- Start URL: `https://edusyncacademic.xo.je/`

## Open and build

1. Install Android Studio (current stable) and Android SDK Platform 35.
2. Open the project folder in Android Studio.
3. Allow Gradle sync to finish. Use JDK 17 if Android Studio asks.
4. Ensure internet connection to access `https://edusyncacademic.xo.je/`.
5. Run the app from Android Studio, or choose **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
6. The debug APK is normally at `app/build/outputs/apk/debug/app-debug.apk`.

## Create a signed release APK

1. In Android Studio choose **Build > Generate Signed Bundle / APK**.
2. Select **APK**, then Next.
3. Create or select a keystore. Keep the keystore and passwords private and backed up.
4. Select the `release` build variant and finish.
5. Find the output under `app/release/` or the output path shown by Android Studio.

## Important network notes

- The app connects to `https://edusyncacademic.xo.je/` over HTTPS.
- If the domain changes, update `START_URL` and `ALLOWED_HOST` in `MainActivity.kt`.

## Included support

- JavaScript and DOM storage for typical PHP web apps
- Back-button navigation
- HTML file input / multi-file selection
- Web geolocation permission for the EduSync host
- External links open in the browser

## Notes / limitations

- This is a WebView wrapper, not a fully rewritten native UI. Existing website pages must be mobile responsive.
- Camera capture through HTML file inputs depends on the website's `<input type="file" accept="image/*" capture>` implementation and Android's document/camera apps.
- WebRTC camera/microphone access (`getUserMedia`) is not granted by this starter project. Add explicit runtime camera/microphone permission handling if your site uses browser-based live video/audio.
- Push notifications, native QR scanning, and background location are not implemented by this starter.
- GPS permission alone does not prove a student is physically in a classroom. Validate coordinates, radius, session, and attendance rules on the PHP server.
