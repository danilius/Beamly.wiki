# Android app

The Android app runs on Android 8 or later (64-bit). It is tested on a Pixel 10 with Android 17. Connect the camera first: see [Connecting the camera](Connecting-the-camera).

## Installing

Download **Beamly-Android-1.0.0.apk** from the [latest release](https://github.com/danilius/Beamly/releases/tag/android-v1.0.0) on your phone, open it and allow the install when Android asks (or build it yourself, see [Building from source](Building-from-source)). On first start Beamly asks for:

- **Notifications:** to show download progress while the screen is off.
- **Photos and media:** to compare the camera with photos already in your gallery.

## Main screen

<img src="images/android-main.png" alt="Main screen, ready to scan" width="270"> <img src="images/android-scanning.png" alt="Main screen while scanning the camera" width="270">

| Item | What it does |
|---|---|
| Camera wireframe | Rotates while Beamly talks to the camera. |
| **Archive destination → Change** | Where downloads go: the phone gallery or a folder you pick. |
| **Download** | Scans the camera and copies every missing file in one go. If the battery is below 25 % it asks first. |
| **Scan Camera** | Reads the card and compares it with the archive without copying anything. Results appear in **Files**. |
| **Cancel** | Stops a scan or download. Completed files stay; the file in progress is discarded and starts again next time. |

Downloads keep running with the screen off, shown in a notification with a **Cancel** action.

The title bar shows the camera's model and the [connection dot](Connecting-the-camera#the-connection-dot). The gear opens **Settings**; the arrow at the top left (or the back gesture) returns to the main screen.

## Where photos are saved

Choose under **Archive destination → Change** or in **Settings**:

- **Phone gallery:** photos go to `Pictures/Beamly/<dd_MM_yyyy>/` and show up in your gallery app. RAW (`.CR2`) files are saved too, though some gallery apps do not display them.
- **A folder you pick:** any folder offered by Android's folder picker, including an SD card, a USB drive, or a cloud app that provides folders. Beamly creates the dated subfolders inside it.

Existing files are never overwritten.

## Tabs

### Files

<img src="images/android-files.png" alt="Files tab after Safe to format?" width="270">

The result of the last scan, one row per camera file, with its status (see [Safe to format?](Safe-to-format#file-statuses)). Use the filter to show only **Needs review** or files that are **Not safe to format**. Tick files and press **Download (n)** to copy just those.

**Safe to format?** checks whether every file on the card has a verified copy. See [Safe to format?](Safe-to-format).

### Thumbs

<img src="images/android-thumbs.png" alt="Thumbs tab with three photos selected (photos blurred)" width="270">

All photos on the card as one long scrolling grid, newest first. Thumbnails download in the background, starting with the ones on screen; tiles still loading show a spinner. Drag the scroll handle to jump far down: that area loads next. Tap photos to select them and press **Download (n)**. **⟳** reloads the thumbnails; **Clear** empties the selection.

Thumbnails pause while Beamly scans or downloads, and continue afterwards.

### Saved
Files downloaded in this session, newest first.

### Camera

<img src="images/android-camera.png" alt="Camera tab (serial number blurred)" width="270">

Battery, card capacity and free space, firmware, and the camera's clock compared with the phone's. **Set camera clock** writes the phone's time to the camera after you confirm; the camera's time zone and daylight saving settings are not changed.

## Settings

<img src="images/android-settings.png" alt="Settings (network name and password blurred)" width="270">


- **Camera address:** the IP address, **Discover** to search the network, **Save** to keep it.
- **Camera Wi-Fi (direct):** joins the camera's own network. See [Connecting the camera](Connecting-the-camera#cameras-own-network-easy-connection).
- **Connection check:** how often the connection dot is confirmed (only when Beamly opens, or every 1 to 30 minutes).
- **Archive destination:** gallery or folder.
