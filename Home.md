# Beamly

Beamly copies photos from a Canon EOS camera over Wi-Fi and checks that every file arrived intact, without EOS Utility or Canon's Camera Connect app. It runs on Windows (a desktop app and a command line) and on Android.

<img src="images/windows-main.png" alt="Beamly on Windows" width="560"> <img src="images/android-main.png" alt="Beamly on Android" width="200">

## What it does

- **Scans the card** and compares every file with your archive, so you can see at a glance what is still missing.
- **Downloads what is missing** into dated folders (`dd_MM_yyyy`), never overwriting anything already there.
- **Answers "Is it safe to format the card?"** by checking that every file on the card has a matching archive copy, with SHA-256 hashes for the files Beamly downloaded.
- **Shows thumbnails** so you can pick individual photos to download.
- **Reads the camera:** battery, card space, firmware and clock. It can set the camera's clock from your PC or phone after you confirm.

## Cameras

Beamly is developed and tested on the **Canon EOS 80D**. Other EOS bodies with Canon's *Connect to smartphone* Wi-Fi function are recognised but untested. Reports from other models are welcome as GitHub issues.

## Download

- **Android:** [Beamly for Android 1.0.0](https://github.com/danilius/Beamly/releases/tag/android-v1.0.0) (Android 8 or later, 64-bit).
- **Windows:** [Beamly for Windows 1.0.1](https://github.com/danilius/Beamly/releases/tag/windows-v1.0.1) (64-bit Windows; nothing else to install).

## Where to start

1. [Connecting the camera](Connecting-the-camera): choose home Wi-Fi, your phone's hotspot or the camera's own network.
2. Then read the page for your device: [Android app](Android-app) or [Windows app and command line](Windows-app-and-command-line).
3. Before formatting a card, read [Safe to format?](Safe-to-format).
4. Something not working? See [Troubleshooting](Troubleshooting).

Developers: [Building from source](Building-from-source).
