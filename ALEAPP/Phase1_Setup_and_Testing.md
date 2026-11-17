# Phase 1 — ALEAPP Setup and Initial Testing

**Student:** Yu Jin Chen  
**Group:** F26_4440_G5  
**Initial setup completed:** 2026-11-13
**Android environment setup:** 2026-11-16
**Documentation updated:** 2026-11-16

## 1. Research completed during proposal preparation
I researched ALEAPP and PhotoRec to understand the difference between finding remaining Android app data and recovering deleted files. I decided to use ALEAPP to examine Telegram and WhatsApp because I want to see what messages, images, or other data might remain after deletion. I also planned to compare the data before and after deletion. So far, I have completed the research and planning, but I haven't started the actual data recovery tests yet.

## 2. Tool Setup and Verification
- Computer: MacBook Air M3
- Operating System: macOS
- ALEAPP Version: 2026.4.5
- Download Source: https://github.com/abrignoni/ALEAPP/releases
- GUI Launch: Success
- CLI --help Test: Success

## 3. Screenshots
### Setup and Initial Testing
- 01_ALEAPP_Installed.png
- 02_ALEAPP_CLI_Test.png
- 03_Telegram_Modules.png
- 04_WhatsApp_Modules.png

### Android Emulator and App
- 05_Android_Emulator
- 06_ADB_Connection_and_Root
- 07_Telegram_Installation
- 08_WhatsApp_Installation
- 09_Installed_Apps

## 4. Testing Status
### November 13 – ALEAPP Setup
- Installed ALEAPP 2026.4.5 on macOS.
- Successfully launched the GUI and tested the CLI.
- Found 13 Telegram modules and 16 WhatsApp modules.

### November 16 – Android Emulator and App Installation
- Set up a Pixel 6 Android 13 (API 33) emulator using Android Studio.
- Configured ADB in Terminal and successfully connected to the emulator.
- Tested `adb root` and confirmed root access with `uid=0(root)`.
- Installed Telegram and WhatsApp APK files using `adb install`.
- Verified both applications using `adb shell pm list packages`.

### Installation Results

| Application | Package Name | Status |
|---|---|---|
| Telegram | `org.telegram.messenger.web` | Success |
| WhatsApp | `com.whatsapp` | Success |

### Commands Used

```bash
adb devices
adb shell getprop ro.build.version.release
adb shell getprop ro.product.model
adb root
adb shell id
adb install Telegram.apk
adb install WhatsApp.apk
adb shell pm list packages | grep -i telegram
adb shell pm list packages | grep -i whatsapp
```

### Current Status

The Android emulator, ADB connection, root access, and both application installations were completed successfully. I have not started creating test messages or extracting application data yet.

## 5. Next Steps
- 11/13 I will prepare controlled test messages and images in Telegram and WhatsApp, obtain accessible Android forensic data, and use ALEAPP to compare artifacts before and after deletion.
- 11/16, I successfully installed Telegram and WhatsApp on the Android emulator. However, I encountered some issues with test account verification, so I couldn't start testing the apps yet. I will continue with the Phase 1 testing once the account login issues are resolved.


## AI use
### ChatGPT (GPT-6, Plus) 
- I Used ChatGPT to organize project steps, create checklists, explain commands, and troubleshoot setup and testing issues.
