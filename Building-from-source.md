# Building from source

Beamly is a .NET 10 solution:

| Project | What it is |
|---|---|
| `Core` | The camera protocol (PTP/IP), discovery, archive comparison and verification. Shared by everything else. |
| `Desktop` | Windows desktop app (WPF). |
| `Cli` | Windows command line. |
| `Phone` | Android app (.NET for Android). |
| `Tests` | Core tests against a loopback camera simulator. |
| `DesktopTests` | Desktop UI tests. |

## Requirements

- .NET 10 SDK
- Android: the .NET Android workload (`dotnet workload install android`), Android SDK 36 and JDK 21

## Build and run

From the repository root:

```powershell
dotnet run --project Tests
dotnet publish Desktop -c Release
dotnet publish Cli -c Release
dotnet build Phone -m:1
```

The desktop app ends up in `Desktop\bin\Release\net10.0-windows\publish\Beamly.exe`. The Android build produces a debug-signed APK in `Phone\bin\Debug\net10.0-android\`; install it with:

```powershell
adb install -r Phone\bin\Debug\net10.0-android\uk.local.cardcheck-Signed.apk
```

## Tests

`Tests` runs the protocol and comparison logic against a simulated camera and a temporary archive. It checks packet handling and comparison, not compatibility with a real camera: test hardware changes on a real body.

## How Beamly talks to the camera

- **Discovery:** SSDP on the local network; the camera's UPnP description (`http://<camera>:49152/upnp/CameraDevDesc.xml`) gives its model and unique ID.
- **Session:** PTP/IP over TCP port 15740, with a client GUID that the camera registers on first connection.
- **Files:** standard PTP storage, handle and object-info operations; thumbnails with GetThumb.
- **Camera readings:** battery, card and clock through standard and Canon EOS properties.

Reference: [Canon EOS 80D Wi-Fi manual](https://gdlp01.c-wss.com/gds/7/0300022727/01/EOS_80D_Wi-Fi_Instruction_Manual_EN.pdf).
