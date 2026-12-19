# Spool (mobile)

*A place for your loose threads.* Spool is the React Native app for people in therapy. You can keep a thought journal between sessions, record a session with everyone's consent, and review an AI-drafted summary with small goals.

It's built with Expo SDK 58, Expo Router, TypeScript and TanStack Query. The backend is [spool-api](https://github.com/jkhandeveloper/spool-api).

## Getting started

```bash
npm install
# Start the API first (see spool-api README); by default the app calls
# http://<the machine running Metro>:3000/api/v1
npx expo start
```

To point at another API, set `EXPO_PUBLIC_API_URL` (for example `EXPO_PUBLIC_API_URL=https://api.example.com/api/v1`). See [.env.example](.env.example).

### Development build required for recording

Live transcription uses [`expo-speech-recognition`](https://github.com/jamsch/expo-speech-recognition), which has native code. Expo Go doesn't include it. Build a development client:

```bash
npx expo run:ios      # or: npx expo run:android
# or in the cloud: npx eas-cli@latest build --profile development
```

In Expo Go or on web, everything else works, and the session screen offers **typed notes** instead of live transcription.

| Script | What it does |
|---|---|
| `npx expo start` | Dev server |
| `npm run typecheck` | `tsc --noEmit` (run `npx expo start` once first to generate typed routes) |
| `npx eslint src` | Lint |
| `npx expo export` | Production bundles for iOS, Android and web |

## CI builds for real phones

[.github/workflows/ci.yml](.github/workflows/ci.yml) runs on every push and pull request. It checks types, runs lint, and bundles the app for iOS, Android and web.

On pushes to `main` (or **Run workflow** under Actions → CI) it also builds installable apps pointed at `https://api.spoolapp.net/api/v1`. Open the run under Actions → CI and download them from **Artifacts** at the bottom. Artifacts are kept for 30 days.

| Artifact | Install on a phone |
|---|---|
| `spool-<version>-<sha>.apk` | Android: copy to the phone and open it (allow "install unknown apps"). Signed with the debug keystore, so it can be sideloaded but not uploaded to Google Play. |
| `spool-<version>-<sha>-unsigned.ipa` | iPhone: iOS only installs signed apps. Sign and install it from a computer with [Sideloadly](https://sideloadly.io) or AltStore using your Apple ID (free Apple IDs: the app expires after 7 days and the iPhone needs Developer Mode on). |

For TestFlight or ad-hoc iPhone builds that install directly, you need an Apple Developer account. The simplest route is EAS: `npx eas-cli@latest build --platform ios --profile preview`, which stores the signing certificates for you. For Google Play, create an upload keystore and add it as secrets, or use EAS Build.

To build the same APK locally (needs JDK 17 and the Android SDK):

```bash
EXPO_PUBLIC_API_URL=https://api.spoolapp.net/api/v1 npx expo prebuild --platform android --clean --no-install
cd android && ./gradlew assembleRelease   # → android/app/build/outputs/apk/release/app-release.apk
```

## Test native iOS from Windows

Use a remote iOS Simulator through Expo, controlled in your Windows browser. This
runs a native simulator build of Spool. The `*-unsigned.ipa` from CI targets
physical iPhones and cannot be installed in a simulator. Testing that exact IPA
requires signing and installing it on an iPhone.

Prerequisites: Node.js/npm, an Expo account with Expo Simulators access (currently
a paid-plan feature), and this project linked to that account. From PowerShell in
`spool-mob`, complete the one-time setup:

```powershell
npx.cmd eas-cli@latest login
npx.cmd eas-cli@latest init
```

`init` creates or links the Expo project and adds its project ID to app config.
Then build the standalone simulator app (no Apple signing account or local Mac
needed):

```powershell
npm.cmd run ios:simulator:build
```

Wait for the cloud build to finish and copy its build ID. Start the simulator:

```powershell
npm.cmd run ios:simulator:start -- --build-id YOUR-BUILD-ID
```

Replace `YOUR-BUILD-ID` with the UUID printed by Expo. The launcher checks account
availability before starting a device, then prints a browser preview link. Open
it and sign into Expo to interact with Spool. Sessions stop after 30 minutes or
10 idle minutes. To inspect or stop your session sooner:

```powershell
npm.cmd run ios:simulator:status
npm.cmd run ios:simulator:stop
```

The `ios-simulator` profile in `eas.json` uses the same hosted API as CI. Use a test
account; data entered in this build goes to that API. Override the profile's
`EXPO_PUBLIC_API_URL` for a staging API reachable from the remote device. Rebuild
after source or configuration changes. Session credentials in `.env.eas-simulator`
are ignored by Git.

### Appetize.io

Do not upload the `*-unsigned.ipa` artifact to Appetize. That file is a device
build. Appetize needs the simulator `.app` bundle, compressed as a `.zip`. On a
push to `main`, the CI workflow produces an artifact named
`spool-<version>-<sha>-simulator.zip`; download that artifact from the
`iOS app (unsigned .ipa + Appetize simulator build)` job and upload the ZIP to Appetize. The archive
must contain `Spool.app` at its root, which the workflow does automatically.

Check welcome/sign-in, journal entries, appointments, session consent, typed notes,
and summary review. Verify microphone transcription, notifications, signing, and
other hardware-dependent behavior separately on a real iPhone. A simulator run
does not prove the device IPA will install or behave identically.

For a quick browser-only preview of shared screens, run `npm.cmd run web`; it does
not test native iOS behavior. Reference: [Expo's Windows simulator workflow](https://docs.expo.dev/eas/simulators/how-to/work-without-a-mac/).

## Brand assets

The app icons and splash are generated from the supplied brand artwork by [scripts/make-icons.cjs](scripts/make-icons.cjs):

- `assets/images/logo-source.jpg` — square Spool wordmark used for app and in-app icons.
- `assets/images/splash-source.jpg` — Spool wordmark, tagline and thread flourish used on launch.

| Asset | Used for |
|---|---|
| `icon.png`, `ios-light.png`, `ios-dark.png`, `ios-tinted.png` | iOS app icon (light, dark and tinted appearances); the full-bleed square is masked by iOS |
| `android-icon-foreground.png` + white background | Android adaptive icon (wordmark kept inside the safe zone) |
| `android-icon-monochrome.png` | Android 13+ themed icon |
| `splash-icon.png` / `splash-icon-dark.png` | iOS branded white splash with wordmark, tagline and thread flourish |
| `splash-android.png` | Android splash: the same artwork, square, fitted inside the circle Android 12+ masks the splash icon to (so nothing is clipped) |
| `spool-mark.png` | In-app `Logo` component in [src/components/ui.tsx](src/components/ui.tsx) (Welcome screen) |

To regenerate after changing the logo:

```bash
npm install --no-save sharp
node scripts/make-icons.cjs assets/images/logo-source.jpg assets/images/splash-source.jpg assets/images /tmp/spool-brand-preview
npx expo prebuild --clean --no-install   # or let CI/EAS do it
```

## Screen map

Numbers match the concept wireflow (`01`–`12` mocked up, `P1`–`P10` proposed).

| Screen | Route |
|---|---|
| 08 Welcome | `/welcome` |
| P1 Account access | `/sign-up`, `/sign-in`, `/forgot-password`, `/reset-password` |
| 09 Privacy & setup (incl. journal-only route) | `/privacy` |
| 01 Today | `/` (tab) |
| 10 Calendar | `/calendar` (tab) |
| 11 Your sessions | `/sessions` (tab) |
| P2 More / settings | `/more` (tab), `/settings/*` |
| 02 New session (consent + prompt selection) | `/session/new` |
| 03 Live session + P5 recording states | `/session/live` |
| P5 Processing / recovery | `/session/[id]/processing` |
| 12 Review summary | `/session/[id]/review` |
| 04 Saved session summary | `/session/[id]` |
| 05 Next appointment | `/appointment/new` |
| P7 Appointment details | `/appointment/[id]` |
| 06 Journal list · 07 New entry · P6 Entry detail | `/journal`, `/journal/new`, `/journal/[id]` |
| P3 Meditation player | `/meditation/[id]`, `/meditations` |
| P4 Goal detail / check-in | `/goal/[id]`, `/goals` |
| P8 Graduation | `/graduation` |
| P9 Data & privacy details | `/settings/privacy` |
| P10 Everyday states | Loading, empty, offline/error and confirmation states in [src/components/ui.tsx](src/components/ui.tsx), used on every screen |

Routing uses guarded stacks ([src/app/_layout.tsx](src/app/_layout.tsx)):

- Signed out → Welcome and the account screens.
- Signed in without a privacy review → Privacy & setup.
- Otherwise → the app.

## How recording works (privacy)

- Recording starts only after the consent script is read and **Everyone has agreed** is ticked.
- Speech is transcribed **on the device** (`requiresOnDeviceRecognition: true`, `persist: false`), so no audio file is written or uploaded. On devices without on-device recognition, the app doesn't fall back to cloud recognition. It offers typed notes instead.
- This works the same on iOS and Android. Android needs on-device recognition (Android 13 or later with Google's speech service) and the English offline model, which the app asks Android to download the first time.
- When the session ends, only the transcript text goes to the API. It's held in memory on the phone until the upload succeeds, so an interrupted upload can be retried (P5). The API deletes the transcript once the summary draft exists.
- The user reviews and edits every summary before saving. Unticking **Keep this summary** keeps only the goals.

## Project layout

```
src/app/          routes (Expo Router)
src/components/   UI kit (ui.tsx), privacy copy, forms, waveform
src/hooks/        useRecorder (speech), useAction, theme/font scale
src/lib/          API client + token refresh, auth context, notifications, formatting
```

Tokens: the refresh token lives in SecureStore (Keychain/Keystore), and the access token only in memory. Local notifications cover the daily check-in and appointment reminders.

Unsigned iOS simulator previews can report a missing Keychain entitlement. Only
for that error on a simulator, Spool keeps the refresh token in memory. Sign-in,
sign-up, token refresh and sign-out work for that run; restarting the app requires
signing in again. Physical devices continue to require Keychain/Keystore. Rebuild
and upload the simulator ZIP after changing the app; an existing Appetize upload
does not receive local source changes. If an earlier signup displayed this error,
the account may already exist: use **Sign in** with the same credentials.

Run `npm test` for the storage/session regression checks, alongside lint and typecheck.

## Known gaps

- Password reset emails depend on the API getting a mail provider. In development, the API returns the reset code directly and the app uses it.
- Transcription language is fixed to `en-US`.
