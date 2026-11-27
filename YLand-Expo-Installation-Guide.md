# YLand Expo Installation Guide

Use this to ship the C-end **APK** for sideload / site download. Follow it so the package name, signing key, and version code stay consistent, and so web-only APIs do not crash Android on launch.

Do not commit secrets, `.env` files, or a Google client secret.

Chinese version: [YLand-Expo-Installation-Guide.zh.md](./YLand-Expo-Installation-Guide.zh.md)

## Account and project

| Item | Value |
|------|--------|
| Expo account | `yland-app` (`ylanddeveloper@gmail.com`) |
| Project | `@yland-app/yland-expo-client` |
| Display name | `YLand` (`name` in `app.json`) |
| Slug | `yland-expo-client` (do not change) |
| Android package | `ai.yland.app` (do not change; Google Sign-In is bound to it) |
| EAS projectId | `62475901-f5d6-40e1-b279-49e240777e6f` |
| Signing | EAS cloud keystore `Build Credentials 0EkV9e8RDk` (do not replace) |
| Production API | `https://www.yland.ai` |

Google Cloud project **YLand-Dev**:

- Put only the **Web client ID** in the app / EAS `env` as `EXPO_PUBLIC_GOOGLE_CLIENT_ID`.
- The **Android client** is package `ai.yland.app` plus the release SHA-1. **Do not** put that Android client ID in the app.

Current release SHA-1:

```text
A5:47:F5:7A:84:B3:84:8F:6F:01:E5:B3:83:41:E5:76:1C:F1:45:E9
```

A new keystore changes the SHA-1 and breaks Google Sign-In.

## First-time machine setup

In `yland-expo-client`:

```bash
npm install
npx eas-cli login
npx eas-cli whoami
```

`whoami` must be `yland-app`. If this machine has more than one Expo account, add `--account yland-app` to later commands.

If the project is not linked yet:

```bash
npx eas-cli init --account yland-app --id 62475901-f5d6-40e1-b279-49e240777e6f
```

Align dependencies only when doctor reports errors. Do not bump major versions casually:

```bash
npx expo-doctor
npx expo install --fix
```

## Which profile to build

| EAS profile | Artifact | Use |
|-------------|----------|-----|
| `android_full` | **APK** | Site “Get the app” download. Use this for internal testing. |
| `android_gp` | AAB | Google Play later. Do not give this to testers to install. |
| `ios_lite` | IPA | App Store. Not used yet. |

`android_full` is already set to:

- `buildType: apk`
- `arm64-v8a` only (real phones; an x86 PC emulator cannot install this APK)
- `autoIncrement: true` (cloud `versionCode` +1 each build, so users can install over the old app **without uninstalling**)
- `EXPO_PUBLIC_API_BASE=https://www.yland.ai`
- `EXPO_PUBLIC_GOOGLE_CLIENT_ID` = the Web client ID

## Build the APK (every release)

```bash
cd yland-expo-client
npx eas-cli whoami
npx eas-cli build --platform android --profile android_full
```

If you must include uncommitted files (Windows PowerShell):

```powershell
$env:EAS_NO_VCS='1'
npx eas-cli build --platform android --profile android_full
```

Do not skip the cloud credentials. Do not create a new keystore. Builds:

https://expo.dev/accounts/yland-app/projects/yland-expo-client/builds

The download URL looks like:

```text
https://expo.dev/artifacts/eas/xxxxx.apk
```

Expo artifact URLs expire in about **30 days**. After that, rebuild, or host the APK on your own CDN / object storage and update the download URL.

Sideload shows Android’s “this app is unsafe” warning. That cannot be removed in code. Play Store installs do not show it.

## After the build: three steps

1. Put the new URL in `apk` inside `src/config/appDownloads.ts`.
2. Commit and push to GitHub `main`.
3. Update the C-end site on the server so the footer points at the new APK:

```bash
bash /opt/yland/yland-api/scripts/update-from-github.sh expo
```

Phones download the APK from Expo, **not** from this web deploy. The deploy only updates the download button.

If `versionCode` is higher than the installed app and the signing key is unchanged, install the new APK over the old one. No uninstall.

Website APK downloads **do not auto-update**. The user still taps Install each time. Silent updates need Google Play, or an in-app update check later.

## Smoke test

1. Open the app. Discover must appear. It must not close immediately.
2. All five tabs open: Discover / Categories / Rankings / 1YDA Go / My.
3. The sign-in screen opens. Google Sign-In should show the account picker, not crash.
4. The app name is **YLand**.

## Do not

- Do not change `android.package` (must stay `ai.yland.app`).
- Do not replace the EAS signing keystore.
- Do not lower `versionCode` or turn off `autoIncrement` on `android_full`.
- Do not put the Android OAuth client ID in the app. Token `aud` must be the Web client ID.
- Do not read `window.location` or `sessionStorage` on the native startup path. Android defines `window` but has no page URL; the root layout will crash. Gate with `Platform.OS === 'web'`, not `typeof window === 'undefined'`.
- Do not ship the `android_gp` AAB, or an x86 emulator APK, as the public download.

## Troubleshooting

**Install-over fails / “app already exists”.**  
The old APK has the same or a higher `versionCode`, or a different signing key. `android_full` now increments the version. Keep using the default EAS keystore.

**Google Sign-In fails.**  
Check package `ai.yland.app`, the SHA-1 above, Web client ID in the app, and test users if the consent screen is in Testing. Google Cloud changes can take a few minutes.

**Web works, APK closes on launch.**  
Look for browser APIs at module top level. Do not treat “GMS / no GMS” as the cause. Both kinds of phones crashed for that reason last time.
