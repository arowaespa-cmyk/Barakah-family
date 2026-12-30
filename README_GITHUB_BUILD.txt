Barakah Family — APK build from phone using GitHub Actions

1. Download and extract this ZIP on your phone.
2. Create a GitHub repository at https://github.com/new named BarakahFamily.
3. Upload the CONTENTS of the extracted BarakahFamilyAndroid folder to the repository root. Make sure app/, build.gradle, settings.gradle, gradle.properties, and .github/ are at the root; do not upload the outer folder nested inside the repo.
4. Open the repository Actions tab and enable Actions if asked.
5. Select workflow “Build Barakah Family APK” and tap Run workflow. Alternatively, uploading files to main triggers it.
6. Wait for a successful green run, open it, scroll to Artifacts, and download BarakahFamily-debug-apk.zip.
7. Extract the artifact ZIP and install app-debug.apk on your Android phone. Allow install from unknown apps if Android asks.

This is a debug APK for personal testing, not a Play Store release. Routine marks are saved locally in WebView storage on this device.
