# Android APK Conversion & Google AdMob Setup Guide

SKYSTRIKE: Wing Command is prepared for conversion to an Android APK/AAB via **Capacitor** with **@capacitor-community/admob** using Google's **official AdMob test IDs** during development.

## 1. Prerequisites

- Node.js 18+
- Android Studio (with Android SDK Platform 34+ and Build-Tools)
- JDK 17+

## 2. Install Capacitor & AdMob Plugin (Run locally after export)

```bash
npm install @capacitor/core @capacitor/cli @capacitor/android @capacitor-community/admob
```

Build the web bundle:

```bash
npm run build
```

Add the Android project (first time only — `capacitor.config.ts` is already configured):

```bash
npx cap add android
npx cap sync android
```

## 3. Configure Official Google AdMob Test App ID

Add the following `<meta-data>` tag inside `<application>` in `android/app/src/main/AndroidManifest.xml`:

```xml
<meta-data
    android:name="com.google.android.gms.ads.APPLICATION_ID"
    android:value="ca-app-pub-3940256099942544~3347511713" />
```

### Official Test Ad Unit IDs (Already Configured in `src/services/admob.ts`)

| Ad Format | Official Google Test Unit ID |
| :--- | :--- |
| **App ID** | `ca-app-pub-3940256099942544~3347511713` |
| **Banner** | `ca-app-pub-3940256099942544/6300978111` |
| **Interstitial** | `ca-app-pub-3940256099942544/1033173712` |
| **Rewarded** | `ca-app-pub-3940256099942544/5224354917` |

> **Important:** No fake ads are displayed in browser preview mode. Real Google AdMob ads render exclusively when running inside the native Android shell with the AdMob plugin installed.

## 4. Build Debug / Release APK

Open the Android project in Android Studio:

```bash
npx cap open android
```

- **Debug APK:** `Build > Build Bundle(s) / APK(s) > Build APK(s)`
- **Release Signed APK/AAB:** `Build > Generate Signed Bundle / APK...`

## 5. Going Live (Production)

1. Create your app in the [Google AdMob Console](https://admob.google.com).
2. Replace the test App ID in `android/app/src/main/AndroidManifest.xml`.
3. Update `ADMOB_CONFIG` in `src/services/admob.ts` with your production Ad Unit IDs and set `isTesting: false`.
4. Set `initializeForTesting: false` in `capacitor.config.ts`.
5. Rebuild with `npm run build && npx cap sync android`.
