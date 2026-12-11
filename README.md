# HydraDance — Cross-Platform Water Reminder App

A cross-platform Flutter app (Windows desktop + Android/iOS mobile) featuring a custom animated dancing cartoon mascot generated from the visual reference photos in `C:\AIProject`.

## Features
- **Custom Cartoon Mascot (`assets/mascot/`)**: Idle pose (`mascot_idle.png`) and alternating energetic dance frames (`mascot_dance_1.png`, `mascot_dance_2.png`) layered with 60fps Flutter bounce, sway, tilt, and water/music particle animations.
- **Reminder Pop-up Overlay**: Triggers at your configured interval with the dancing mascot and clear **Done** and **Snooze** buttons.
- **Progressive Snooze Logic**:
  - Snoozes 0–2: Friendly standard hydration prompts.
  - Snoozes 3+: Random funny 3-to-5-word roasts (e.g., *"Drink water, you dry raisin!"*, *"Hydrate or evaporate right now!"*, *"Your kidneys are crying bro!"*).
- **Settings Panel**: Customize reminder interval, snooze duration, active hours (quiet-hours protection), daily glass goal, and chime toggle.
- **Windows System Tray & Foreground Pop-up**: Closing the window minimizes to the Windows system tray (`assets/icons/tray_icon.ico`); when a reminder fires, the window automatically restores and comes to the front.
- **Cheerful Chime (`assets/audio/hydrate_chime.wav`)**: Optional audio alert when the mascot starts dancing.

## Prerequisites & Setup (Windows)

Flutter is not currently installed on `PATH` on this machine. Install it and run the app with:

```powershell
# 1. Install Flutter SDK (via winget) and Git if needed
winget install --id Git.Git -e
winget install --id Google.Flutter -e

# 2. Restart your terminal, then verify Flutter + Windows toolchain
flutter doctor

# 3. Generate native platform runners (windows/, android/, ios/) in this folder
cd C:\AIProject\water_reminder_app
flutter create --platforms=windows,android,ios .

# 4. Install dependencies and run tests
flutter pub get
flutter test

# 5. Run on Windows Desktop
flutter run -d windows

# (Optional) Run on Android / iOS emulator or connected device
flutter run -d android
```

### Android Notification Note
After running `flutter create --platforms=windows,android,ios .`, enable core library desugaring and `POST_NOTIFICATIONS` / exact alarm permissions in `android/app/build.gradle` and `android/app/src/main/AndroidManifest.xml` as required by `flutter_local_notifications` v18 if targeting Android 13+.
