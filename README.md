# Android Activity Logger (consent-based demo)

A small native Android project intended to be opened in VS Code. It records **only actions performed inside this app** (for example, starting a session, adding a note event, and stopping a session). It does not monitor other apps, capture keystrokes, read messages, record calls, track location, or collect screen contents.

Logs are stored in the app's private internal storage and can be uploaded to the user's Dropbox **App folder** after the user explicitly links Dropbox and taps Sync.

## Requirements

- JDK 17
- Android SDK (API 35)
- Android Gradle Plugin 8.7.3 / Gradle 8.9
- VS Code with Kotlin/Java and Android extensions, or Android Studio

> This archive contains the complete project source and Gradle configuration. A Gradle wrapper JAR is not bundled; open the folder in Android Studio or use an installed Gradle 8.9+ (`gradle wrapper --gradle-version 8.9`) to generate wrapper files.

## Open and run

1. Extract the ZIP.
2. Open the `AndroidActivityLogger` folder in VS Code or Android Studio.
3. Let Gradle sync. Ensure Android SDK Platform 35 and Build Tools are installed.
4. In Dropbox, create an app at https://www.dropbox.com/developers/apps.
   - Choose **Scoped access** and **App folder** access.
   - Enable the `files.content.write` scope.
   - Copy the app key.
5. Open `app/src/main/java/com/example/activitylogger/MainActivity.kt`.
6. Replace `PUT_YOUR_DROPBOX_APP_KEY_HERE` with your Dropbox app key.
7. Build and install on an Android device/emulator.

## Dropbox authorization and sync

1. Tap **Connect Dropbox**.
2. The app opens Dropbox's authorization page in the system browser using OAuth 2.0 Authorization Code + PKCE.
3. Sign in and approve the app. Dropbox displays an authorization code because this demo uses a manual code hand-off (no embedded webview and no client secret).
4. Copy the code, return to the app, paste it into the code field, and tap **Authorize**.
5. Tap **Sync to Dropbox**. The log file is uploaded to the app's dedicated Dropbox folder as `activity-log.txt`.

The app key is an identifier, not a secret. Do not put a Dropbox app secret in a mobile app. PKCE is used for the public mobile client. Dropbox's app folder permission limits file access to this app's folder.

## What is recorded

- Session started / stopped
- User-triggered “Add demo activity” events
- Manual Dropbox sync attempts and results

No background service is used. Logging is visible and can be paused or cleared by the user. No event is uploaded until the user explicitly taps Sync.

## Project structure

```text
AndroidActivityLogger/
├── app/
│   ├── build.gradle.kts
│   └── src/main/
│       ├── AndroidManifest.xml
│       ├── java/com/example/activitylogger/MainActivity.kt
│       └── res/values/styles.xml
├── build.gradle.kts
├── settings.gradle.kts
├── gradle.properties
└── README.md
```

## Notes

- This is an educational starter project, not a production security audit.
- The access token is held in memory only and is not persisted. Reconnect after restarting the app.
- Logs are local to this app's private storage. Uninstalling the app removes them.
- For production, add encrypted token storage backed by Android Keystore, token revocation, retry/backoff, and a privacy policy.
- Android's app sandbox prevents ordinary apps from reading every action across the phone. Do not attempt to bypass that sandbox or Accessibility protections for covert monitoring.
