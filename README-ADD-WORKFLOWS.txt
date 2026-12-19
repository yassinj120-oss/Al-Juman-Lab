Al-Juman Side Lab - GitHub Actions workflows

This package contains the two workflow files to add to the ROOT of your existing GitHub repository.

Required paths:
.github/workflows/build-android.yml
.github/workflows/build-windows.yml

On GitHub mobile:
1. Open the repository main page.
2. Tap Add file > Create new file.
3. For the filename enter exactly: .github/workflows/build-android.yml
4. Paste the full contents of build-android.yml and commit to main.
5. Repeat with filename: .github/workflows/build-windows.yml and paste the second file.
6. Open Actions. Run each workflow manually, or let them run after the commits.

Android output: app-debug.apk (test/debug build, not Play Store signed).
Windows output: Al-Juman-Side-Lab-Setup-1.0.0.exe (if electron-builder completes successfully).

Capacitor config provided by the user is compatible with the expected web folder:
appId: com.aljuman.sidelab
appName: Al-Juman Side Lab
webDir: www

Important: these workflows assume www/index.html exists in the repository root's www folder, and package.json has the build:windows script and electron-builder configuration previously shared.
