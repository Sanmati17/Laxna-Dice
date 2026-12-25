# LaxNa Dice — Android app (offline WebView version)

This is a ready-to-open Android Studio project. The app is a small native
shell (`MainActivity.java`) that shows the dice page full-screen in a WebView.
Everything runs **offline**:

- The page and its script live in `app/src/main/assets/` (`index.html`, `dice.js`).
- Three.js is bundled locally at `app/src/main/assets/vendor/three.min.js`
  (r149 UMD build) — no CDN.
- The manifest requests **no INTERNET permission**, and the WebView blocks
  network loads. Airplane mode is fine.
- The roll tally is saved in the WebView's local storage on the device.

The dice has five faces — **1, 2, 3, 4, 8** — each equally likely. The sixth
side of the cube is a star "maker's mark" that tumbles during rolls but never
lands face-up.

## Requirements

- Android Studio (current version; it bundles JDK 17 and can install the SDK)
- An Android phone with USB debugging enabled, **or** an emulator
  (minSdk 26 = Android 8.0+, targetSdk/compileSdk 35)

## Open and run

1. Unzip this project somewhere convenient.
2. In Android Studio: **Open** → select the unzipped `LaxNaDiceAndroid` folder
   (the one containing `settings.gradle.kts`).
3. Let Gradle sync finish. The first sync downloads the Android Gradle Plugin
   and the Android 15 (API 35) platform if needed — this needs internet once,
   on the computer. The Gradle wrapper (8.9) is included; on macOS/Linux run
   `chmod +x gradlew` once if the Run button complains about it.
4. Pick a device/emulator and press **Run ▶**. The app installs as "LaxNa Dice".
5. To hand someone an installable file: **Build → Build App Bundle(s) / APK(s)
   → Build APK(s)**, then find the APK under
   `app/build/outputs/apk/debug/app-debug.apk`.

## Build in the cloud with GitHub Actions (no Android Studio)

You do not need Android Studio, the Android SDK, or any local install. This
project includes a GitHub Actions workflow that builds the APK on GitHub's
servers:

1. Create a free account at github.com, then **+ → New repository**, name it
   `LaxNaDice` (public repos get free Actions minutes; private repos also get
   a generous monthly free allowance).
2. Unzip this project on your computer. In the new repository click
   **Add file → Upload files**, then drag in **all the contents** of the
   unzipped folder — including the hidden `.github` folder (show hidden
   files if your file manager doesn't select it). The workflow file must end
   up at `.github/workflows/build-android.yml` in the repository root.
   Alternatively, with Git installed:
   `git init && git add . && git commit -m "LaxNa Dice" && git branch -M main`
   then add the repo as `origin` and `git push -u origin main`.
3. Open the repository's **Actions** tab. The push triggers
   "Build LaxNa Dice APK" automatically (or press **Run workflow** to start
   it manually). It installs JDK 17 + Android SDK 35 in the cloud and runs
   `./gradlew assembleDebug`.
4. When the run turns green, open it and download the
   **`LaxNaDice-debug-apk`** artifact at the bottom. Inside the zip is
   `app-debug.apk` — copy it to your phone and install it (allow installs
   from this source if Android asks). Airplane mode is fine: the app is
   fully offline.

Every later push rebuilds the APK the same way. To publish on Google Play
later, generate a signed bundle (see below) — that part needs a signing key,
which you can also create in any later GitHub Actions run or with the
`keytool` command from a JDK.

## Changing the app name or package

- App display name: `app/src/main/res/values/strings.xml` (`app_name`).
- Package name: `namespace`/`applicationId` in `app/build.gradle.kts` **and**
  the folder `app/src/main/java/com/laxnadice/app/` plus the `package` line in
  `MainActivity.java` must all match. The default `com.laxnadice.app` works
  as-is; only change it if you want your own prefix (required to be unique on
  the Play Store — `com.yourname.laxnadice` is suggested there).

## Publishing to Google Play (optional)

1. **Build → Generate Signed App Bundle / APK → Android App Bundle**, and
   create a signing key when asked. **Back up that keystore file and its
   passwords somewhere safe** — without them you can never update the app.
2. Register a Google Play Console developer account (one-time $25 fee).
3. Create the app, upload the `.aab`, add screenshots (capture the app on a
   phone/emulator), a short description, and a privacy policy URL. The app
   collects no personal data and has no network access, so the policy can be
   a short paragraph stating that; host it anywhere public (e.g. a GitHub
   Pages page) and paste the URL.
4. Follow the target-API and content-rating prompts in the Console — the
   project already targets API 35.

## Editing the dice page

Edit `app/src/main/assets/index.html` (layout/styles) and
`app/src/main/assets/dice.js` (behaviour). `dice.js` is a plain classic
script using the global `THREE` from the bundled library — no build step.
Re-run the app after edits; no internet is needed on the phone.
