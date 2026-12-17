# Media Library

MODULI Android source — WebViewAssetLoader shell (assets are bundled; no hosted web page required).

Build environment: JDK 17, Android SDK platform 36, Android Studio with Gradle 8.13 wrapper.
Internet is needed ONCE to download Gradle and Maven dependencies; the built app runs its bundled core offline.

Debug APK (direct install): bash ./build-apk.sh debug
Output: app/build/outputs/apk/debug/app-debug.apk

Signed release APK (direct install): set the four MODULI_* signing environment variables then bash ./build-apk.sh release

MODULI_KEYSTORE_PATH, MODULI_STORE_PASSWORD, MODULI_KEY_ALIAS, MODULI_KEY_PASSWORD must remain in your local environment, not in the project.
Create a keystore with Android Studio > Build > Generate Signed Bundle/APK. Retain it securely for future updates.
The version code must increase for each published update.

Native shell: app/src/main/java/com/moduli/runtime/MainActivity.java
Bundled web app: app/src/main/assets/index.html
Bundled resources: app/src/main/assets/assets/
Editable MODULI project: project.moduli.json

Android Studio: open this ZIP after extraction; allow Gradle to sync; choose Build > Build APK(s) or Generate Signed Bundle/APK.

External dependencies: none.
Changing bundled content requires a new app update.

## Build with GitHub Actions (no Android Studio required)

1. Create a GitHub repository and upload the contents of this project folder to its repository root (including the hidden `.github/workflows/android-debug.yml` file).
2. Open the repository's **Actions** tab and allow GitHub Actions if prompted.
3. Select **Build MODULI Android APK** and press **Run workflow**, or push a commit to `main`/`master`.
4. When the run succeeds, open the run and download the `moduli-media-library-debug-apk` artifact.
5. Extract the artifact and install `app-debug.apk` on the Android device. Allow installation from the browser or file manager when Android asks.

The workflow builds a debug APK for testing. A signed release build requires a private keystore and GitHub Actions secrets; never upload keystore passwords or signing files into the repository.
