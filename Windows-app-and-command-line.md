# Windows app and command line

Connect the camera first: see [Connecting the camera](Connecting-the-camera).

## Download

Download **Beamly-1.0.1-win-x64.exe** from [Beamly for Windows 1.0.1](https://github.com/danilius/Beamly/releases/tag/windows-v1.0.1) and run it on 64-bit Windows. It includes the .NET runtime, so there is nothing else to install. The file is unsigned, so Windows SmartScreen may warn about an unknown publisher: choose **More info → Run anyway**.

To check the download, run this in PowerShell and compare the result with `SHA256SUMS.txt` from the release:

```powershell
Get-FileHash .\Beamly-1.0.1-win-x64.exe -Algorithm SHA256
```

The command line is not in the release yet; it needs the .NET 10 runtime and is built from source (see [Building from source](Building-from-source)).

## Desktop app

<img src="images/windows-main.png" alt="Desktop app, ready to scan" width="760">

Open `Beamly-1.0.1-win-x64.exe` (or `Beamly.exe` if you built it yourself). On startup Beamly looks for the camera: it tries the saved address, then searches the local network. The title bar shows the camera's name, a status word and a coloured dot: **Found** means the camera was discovered, **Camera not found** that it was not (see [The connection dot](Connecting-the-camera#the-connection-dot) for every status). A photo session is opened only when needed.

- **Download** scans and copies every missing file into dated `dd_MM_yyyy` folders (`Undated` when the camera gives no date). If the camera reuses a filename and the archive has it only under other dates, Download saves the new photo in its own capture-date folder. Existing files, including suspected partial copies, are never replaced. Below 25 % battery Beamly asks before starting.
- **Info** scans the camera, compares it with the archive and opens **Files** without copying (the Android app calls this **Scan Camera**). **Details** shows the latest comparison.
- **Change** next to the destination makes the path editable: type it or **Browse**, then **OK** or Enter. Escape cancels.
- **Cancel** or Esc stops scans, previews and downloads. Completed files stay; the temporary file of the one in progress is removed.
- The gear opens the camera settings: address, **Discover**, **Save**.

<img src="images/windows-change-folder.png" alt="Changing the archive folder" width="600"> <img src="images/windows-discover.png" alt="Camera settings after Discover (address blurred)" width="600">

<img src="images/windows-downloading.png" alt="Downloading, with the Downloaded tab" width="760">


### Tabs

<img src="images/windows-files.png" alt="Files tab after a scan" width="760">


- **Files:** flagged entries first. Choose **Needs review** to isolate them, or select rows and **Save selected to** for separate copies. **Safe to format?** lives here (see [Safe to format?](Safe-to-format)).
- **Thumbnails:** 12 previews per page; previews load in the background and appear as they arrive. Tick images across pages and **Download selected**.
- **Downloaded:** files saved in this session, newest first.
- **Camera:** battery, clock, card and firmware. Click the camera name in the title bar to open it without scanning photos. **Set camera clock** writes the PC's time to the camera after you confirm.

<img src="images/windows-thumbnails.png" alt="Thumbnails tab with three photos ticked" width="760">

<img src="images/windows-downloaded.png" alt="Downloaded tab after a batch" width="760">

<img src="images/windows-camera.png" alt="Camera tab (serial number and address blurred)" width="760">

## Command line

Run `Cli.exe` without arguments to be asked for the camera address and archive folder, or pass them directly:

| Command | What it does |
|---|---|
| `Cli <camera-ip>` | Lists every file on the card. |
| `Cli <camera-ip> <archive-folder>` | Compares the card with the archive. |
| `Cli missing <camera-ip> <archive-folder>` | Copies every file missing from the archive. Run a comparison first to preview. |
| `Cli batch <camera-ip> <output-folder> <file> [file ...]` | Copies the named files. |
| `Cli download <camera-ip> <file> <output-file> [reference-file]` | Copies one file. With a reference copy from the SD card it requires an exact SHA-256 match. |
| `Cli recheck <saved-report> <archive-folder>` | Re-compares a saved report against the archive without contacting the camera. |

Examples:

```powershell
Cli 192.168.1.68 "D:\Photos"
Cli missing 192.168.1.68 "D:\Photos"
Cli download 192.168.1.68 IMG_1100.CR2 D:\test\IMG_1100.CR2
```

Each command opens a new camera session. Transfers stream to a temporary file beside the destination, which is removed if the transfer fails; a destination is never overwritten.

## Settings folder

Beamly keeps its settings in `%LOCALAPPDATA%\Beamly`:

- `camera-client.txt`: this installation's client ID, which the camera registers.
- `downloads.tsv`: every file Beamly downloaded, with its SHA-256 hash, used by [Safe to format?](Safe-to-format).
