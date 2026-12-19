# Al-Juman Side Lab — Android + Windows

This project wraps the supplied Al-Juman Side Lab HTML application for Android (Capacitor) and Windows (Electron). The existing application interface and its HTML/JavaScript are kept in `www/index.html`.

## Build APK and Windows installer automatically

1. Create a new GitHub repository.
2. Upload all files and folders in this project to the repository root (including `.github`).
3. Open the repository's **Actions** tab.
4. Run **Build Android APK** to obtain `app-debug.apk` from the workflow artifact.
5. Run **Build Windows EXE** to obtain the Windows installer `.exe` from its workflow artifact.

Both workflows also run automatically when you push to the `main` branch.

## Local development

Requires Node.js 22. Run `npm install`.

- Desktop preview: `npm run start:desktop`
- Windows installer (on Windows): `npm run build:windows`
- Android: `npx cap add android`, then `npx cap sync android`; open the generated `android` folder in Android Studio or run Gradle with Android SDK installed.

## Important notes

- The APK workflow currently creates a **debug APK** for installation/testing, not a Play Store-signed release.
- A signed Android release requires a keystore and securely configured GitHub secrets.
- Browser storage such as localStorage/IndexedDB is stored within each platform's app data. The Android and Windows installations do not automatically share one database; use the app's backup/export features to move data between devices.
- Verify printing, barcode camera/scanner access, and backup/restore on the target devices. Native device permissions may require additional integration depending on the hardware.
