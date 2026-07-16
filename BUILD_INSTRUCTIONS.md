# 📱 PhoneIQ — Android Build Instructions

## Prerequisites

1. **JDK 17** — [Download Temurin 17](https://adoptium.net/temurin/releases/?version=17)
2. **Android Studio** (recommended) OR Android Command-Line Tools
3. **~2GB free RAM** for Gradle build

## Quick Build (3 commands)

```bash
# 1. Clone this repo
git clone https://github.com/RJrazz4/phoneiq-android.git
cd phoneiq-android/app

# 2. Set environment
export JAVA_HOME=/path/to/jdk-17
export ANDROID_HOME=/path/to/android-sdk

# 3. Build the .aab (Play Store bundle)
./gradlew bundleRelease --no-daemon
```

**Output:** `app/app/build/outputs/bundle/release/app-release.aab`

## Build APK (for testing)

```bash
./gradlew assembleRelease --no-daemon
```

**Output:** `app/app/build/outputs/apk/release/app-release-unsigned.apk`

## Sign the APK/AAB

```bash
# Sign APK
jarsigner -verbose -sigalg SHA256withRSA -digestalg SHA-256 \
  -keystore ../phoneiq-keystore.jks \
  -storepass phoneiq123 \
  app/app/build/outputs/apk/release/app-release-unsigned.apk phoneiq

# Align APK
zipalign -v 4 \
  app/app/build/outputs/apk/release/app-release-unsigned.apk \
  app-release-signed.apk
```

## Using Android Studio

1. Open the `app/` folder in Android Studio
2. Android Studio will sync Gradle automatically
3. Build → Generate Signed Bundle/APK
4. Select `.aab` for Play Store upload
5. Use the keystore at `phoneiq-keystore.jks` (password: `phoneiq123`, alias: `phoneiq`)

## Project Configuration

| Field | Value |
|-------|-------|
| App Name | PhoneIQ |
| Package ID | `com.phoneiq.app` |
| Version | 1.0.0 (versionCode: 1) |
| Min SDK | 23 (Android 6.0) |
| Target SDK | 36 |
| Start URL | https://rjrazz4.github.io/mobile-experience-hub/ |
| Theme | `#131921` (dark navy) |
| Orientation | Portrait |

## Keystore Details

| Field | Value |
|-------|-------|
| File | `phoneiq-keystore.jks` |
| Password | `phoneiq123` |
| Alias | `phoneiq` |
| Key Password | `phoneiq123` |
| SHA-256 | `7C:8D:2D:68:5E:BD:FC:D3:70:71:5A:08:F1:9A:52:84:04:99:4D:17:5D:11:91:7F:8A:52:47:10:C3:3E:D2:BE` |

⚠️ **IMPORTANT:** For Play Store production, generate a NEW keystore with a strong password. 
This keystore is for development/testing only.

## Play Store Upload

1. Go to [Google Play Console](https://play.google.com/console)
2. Create New App → "PhoneIQ"
3. Release → Production → Create Release
4. Upload `app-release.aab`
5. Fill in store listing details

## Digital Asset Links (already deployed)

The `assetlinks.json` is live at:
```
https://rjrazz4.github.io/mobile-experience-hub/.well-known/assetlinks.json
```

This ensures Chrome renders the app full-screen without the URL bar.

## OTA Updates

Since this is a TWA (Trusted Web Activity), updates are automatic:
- Update the web app at `rjrazz4.github.io/mobile-experience-hub/`
- The Android app automatically loads the latest version
- No Play Store re-publish needed for content/feature changes
- Only re-publish for: version bump, icon change, or signing key change
