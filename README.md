# Pneuma SGU Android

Android WebView application that runs the supplied Pneuma/SGU HTML interface locally.

## Build APK with GitHub Actions

1. Upload the contents of this folder to a GitHub repository.
2. Open **Actions** and select **Build Android APK**.
3. Press **Run workflow** (or push to `main` / `master`).
4. When the workflow finishes, open its run, find **Artifacts**, and download **Pneuma-SGU-APK**.
5. Extract the artifact ZIP; install `app-debug.apk` on your Android phone.

The workflow builds a debug APK. It is suitable for testing and direct installation; publishing to Google Play requires a separately signed release build.
