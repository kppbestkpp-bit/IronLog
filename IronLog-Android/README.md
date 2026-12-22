# IronLog Android project

`www/index.html` is the IronLog app (single file). This folder wraps it with Capacitor so it can be built into an APK.

## Option A: build on your computer
Needs Node 18+, JDK 17 and Android Studio (or the Android SDK).
```
npm install
npm run setup      # creates the android/ project once
npm run apk        # builds android/app/build/outputs/apk/debug/app-debug.apk
```
Copy `app-debug.apk` to your phone and open it (allow "install unknown apps" when asked).

## Option B: build free in the cloud (no installs)
1. Create a new GitHub repository and upload everything in this folder (keep the `.github` folder).
2. Open the Actions tab, run "Build IronLog APK".
3. When it finishes, download `IronLog-debug-apk` from the run page and unzip it.

## Updating the app later
Replace `www/index.html` with the new IronLog.html, then run `npm run apk` (or re-run the workflow).

## Notes
- The APK is a debug build (signed with a debug key). That is fine for your own phone. Play Store needs a release-signed build.
- Your data lives inside the app's own storage. Use Settings -> Backup in IronLog before uninstalling, because uninstalling erases it. Data in the browser version is separate from the APK's data; move it with Backup/Restore.
- Screenshot OCR for runs needs internet the first time it is used.
