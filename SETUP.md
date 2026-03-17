# Banana Climbing Community – Setup & Test Environment

This guide walks you through setting up the mobile project and running it in **iOS Simulator** and **Android Emulator** on your MacBook.

---

## 1. Prerequisites

- **Node.js** (LTS, e.g. 20.x): [nodejs.org](https://nodejs.org) or `nvm`
- **npm** (comes with Node) or **Yarn**
- **Git**

Check versions:

```bash
node -v   # e.g. v20.x
npm -v
git -v
```

---

## 2. iOS Simulator (Mac only)

### 2.1 Install Xcode

1. Open **App Store** on your Mac.
2. Search for **Xcode** and install it (large download, 10GB+).
3. After install, open **Xcode** once and accept the license.

### 2.2 Install Xcode Command Line Tools (if needed)

```bash
xcode-select --install
```

If you already have Xcode, ensure the path is set:

```bash
sudo xcode-select -s /Applications/Xcode.app/Contents/Developer
```

### 2.3 Install an iOS Simulator

1. Open **Xcode**.
2. Go to **Xcode → Settings** (or **Preferences**) → **Platforms** (or **Components** in older Xcode).
3. Click **+** and add a version of **iOS** (e.g. **iOS 18** or latest). This downloads the simulator runtime.

Or via command line (list available runtimes):

```bash
xcrun simctl list runtimes
```

To boot the default simulator:

```bash
open -a Simulator
```

---

## 3. Android Emulator

### 3.1 Install Android Studio

1. Download: [developer.android.com/studio](https://developer.android.com/studio).
2. Install **Android Studio** (drag to Applications).
3. Open it and complete the setup wizard (install Android SDK and tools).

### 3.2 Install SDK & Create a Virtual Device (AVD)

1. In Android Studio: **More Actions** or **Configure → SDK Manager**.
2. **SDK Platforms**: select at least one **API level** (e.g. **API 34** or **API 35**). Install.
3. **SDK Tools**: ensure **Android SDK Build-Tools**, **Android Emulator**, and **Android SDK Platform-Tools** are installed.
4. **Create AVD**: **Tools → Device Manager** (or **AVD Manager**).
   - **Create Device** → pick a phone (e.g. **Pixel 8**).
   - **Next** → select a **system image** (e.g. **API 34**) and download if needed.
   - **Finish**.

### 3.3 Set ANDROID_HOME (required for CLI)

Add to `~/.zshrc` (or `~/.bash_profile`):

```bash
export ANDROID_HOME=$HOME/Library/Android/sdk
export PATH=$PATH:$ANDROID_HOME/emulator
export PATH=$PATH:$ANDROID_HOME/platform-tools
```

Then:

```bash
source ~/.zshrc
```

Verify:

```bash
echo $ANDROID_HOME
adb version
```

### 3.4 Start the Android Emulator

- From Android Studio: **Device Manager** → click **Run** (▶) on your AVD.

Or from terminal (list AVDs first):

```bash
emulator -list-avds
emulator -avd <your_avd_name>
```

---

## 4. Project Setup

From the repo root:

```bash
cd /path/to/BananaClimbingCommunityPlatform
npm install
```

---

## 5. Run the App

### Start the dev server

```bash
npm start
```

This opens the Expo dev server and a QR code in the terminal.

### Option A: iOS Simulator

1. Start the simulator: `open -a Simulator` (or open **Simulator** from Xcode).
2. With `npm start` running, press **i** in the terminal, or run in another terminal:

   ```bash
   npm run ios
   ```

The app will open in the iOS Simulator.

### Option B: Android Emulator

1. Start your AVD (from Android Studio or `emulator -avd <name>`).
2. With `npm start` running, press **a** in the terminal, or run:

   ```bash
   npm run android
   ```

The app will open in the Android Emulator.

### Option C: Physical device with Expo Go

1. Install **Expo Go** from the App Store (iOS) or Play Store (Android).
2. Ensure phone and Mac are on the same Wi‑Fi.
3. Run `npm start` and scan the QR code with your phone (Camera on iOS, Expo Go on Android).

---

## 6. Quick Reference

| Task                 | Command / Action                          |
|----------------------|-------------------------------------------|
| Install dependencies | `npm install`                             |
| Start dev server     | `npm start`                               |
| Open iOS Simulator   | `npm run ios` or press **i** after start  |
| Open Android Emulator| `npm run android` or press **a** after start |
| Open iOS Simulator app | `open -a Simulator`                     |
| List Android AVDs    | `emulator -list-avds`                     |

---

## 7. Troubleshooting

- **`npm install` fails with `UNABLE_TO_GET_ISSUER_CERT_LOCALLY`**
  - Your network or a proxy is breaking SSL to the npm registry. Try:
    1. Run `npm install` in your **local terminal** (not inside an IDE sandbox).
    2. If you’re on a corporate network/VPN, disconnect VPN or use a different network and run `npm install` again.
    3. As a last resort only if you understand the risk: `npm config set strict-ssl false`, then run `npm install`. Set it back with `npm config set strict-ssl true` afterward.
  - If you use **Yarn**: `corepack enable` then `yarn install`.

- **`npm warn Unknown env config "devdir"`**
  - Remove the invalid config: `npm config delete devdir` (then run `npm install` again).

- **“Expo not found” or “command not found”**  
  Run from project root and use `npx`: e.g. `npx expo start`, `npx expo start --ios`.

- **iOS: “Unable to boot device”**  
  In Xcode → Settings → Platforms, (re)install the iOS version you’re using.

- **Android: “No connected devices”**  
  Start the emulator first; run `adb devices` to confirm it’s listed.

- **Port 8081 in use**  
  Stop other Metro/Expo processes or run: `npx expo start --port 8082`.

- **Reset project**  
  `rm -rf node_modules .expo && npm install` then `npm start` again.

---

## 8. App Icons (optional)

To add custom icons later, place in `assets/`:

- `icon.png` — 1024×1024 px (iOS/Android).
- `adaptive-icon.png` — 1024×1024 px (Android adaptive icon).

Then in `app.json`, under `expo`, add:

```json
"icon": "./assets/icon.png",
"android": {
  "adaptiveIcon": {
    "foregroundImage": "./assets/adaptive-icon.png",
    "backgroundColor": "#ffffff"
  }
}
```

You’re ready to develop and test the Banana Climbing app on simulators and devices.
