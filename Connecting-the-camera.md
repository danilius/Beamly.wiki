# Connecting the camera

Beamly talks to the camera with the same protocol as Canon's smartphone app (PTP/IP on TCP port 15740). The camera must be in **Connect to smartphone** mode and waiting for a connection. There are three ways to put the camera and Beamly on the same network.

| | Home Wi-Fi | Phone hotspot | Camera's own network (Easy connection) |
|---|---|---|---|
| Camera joins | your router | your phone's hotspot | nobody: the camera *is* the access point |
| Works with | Windows and Android | Android (and a PC joined to the hotspot) | Android (and a PC joined to the camera) |
| Internet on the phone | yes | yes (mobile data) | Wi-Fi has no internet; mobile data still works |
| Discovery | depends on the router | yes | yes |

## Registering Beamly on the camera

The 80D remembers each phone or PC per connection set. Register once for each way you connect.

1. On the camera, enable **Wi-Fi/NFC**, then choose **Wi-Fi function → Connect to smartphone**.
2. Register a new connection:
   - **Home Wi-Fi or hotspot:** choose the network option, select your router or your phone's hotspot and enter its password.
   - **Direct:** choose **Easy connection**. The camera starts its own network, named like `XXXX-123_Canon0A`.
3. Leave the camera on the waiting screen and start Beamly.
4. The first time, the camera asks whether to connect to **Beamly**. Approve it, and allow access to **all images**.

Each Beamly installation has its own client ID, so a phone and a PC are registered separately. If the camera later says *refused pairing*, see [Troubleshooting](Troubleshooting#camera-refused-pairing).

## Finding the camera's password (Easy connection)

> **The 80D does not show the Easy connection password on the connection screen.** It is shown only when you **edit the connection's settings** on the camera. Open the registered Easy connection, choose to edit or review its settings, and note the network name (SSID) and password.

## Home Wi-Fi

Beamly finds the camera automatically with SSDP (the same discovery Canon's app uses). Some routers do not pass these discovery messages between devices; if Beamly cannot find the camera, enter its IP address by hand:

- Look up the camera in your router's list of connected devices, or
- read it on the camera's Wi-Fi information screen.

Enter it in **Settings → Camera address** and press **Save**. Beamly remembers the camera's unique ID, so it can find it again if the address changes.

The camera and your PC or phone must be on the same network, with wireless client isolation (sometimes called *AP isolation* or *guest mode*) turned off.

## Phone hotspot

Turn on your phone's hotspot, register it on the camera as above, and open Beamly on the same phone. Discovery works over the hotspot. A PC can join the same hotspot and use Beamly too.

## Camera's own network (Easy connection)

Android normally leaves a Wi-Fi network that has no internet, and the camera's network never has internet. Beamly therefore joins it itself:

<img src="images/android-settings.png" alt="Camera Wi-Fi (direct) in Settings (network name and password blurred)" width="270">

1. In Beamly open **Settings** (the gear) → **Camera Wi-Fi (direct)**.
2. Enter the camera's network name and password (see [Finding the camera's password](#finding-the-cameras-password-easy-connection)).
3. Tap **Join camera Wi-Fi** and approve the network when Android asks (only the first time).

Beamly holds the connection while it is open and rejoins it if it drops. Your phone keeps using mobile data for internet. Tap **Leave** to let Android go back to your usual Wi-Fi. After Beamly restarts, tap **Join camera Wi-Fi** again.

On Windows, join the camera's network from the Wi-Fi menu like any other network; the camera's address there is usually `192.168.1.2`.

## The connection dot

Beamly's title bar shows the camera's name with a dot beside it.

**Android** shows just the name and the dot:

- **Green:** the camera answered.
- **Amber:** Beamly is checking.
- **Red:** the camera did not answer, or refused the connection. Wake it and return it to the *Connect to smartphone* screen.

**Windows** adds a word after the name, for example *EOS 80D / Found*:

| Dot | Status | Meaning |
|---|---|---|
| Green | **Found**, **Connected**, **Session complete** | The camera was discovered, is in use, or the last operation finished. |
| Amber | **Searching for camera…**, **Connecting**, **Camera not found**, **Choose camera in Settings**, **Discovery unavailable** | Beamly is looking for the camera, did not find it, found more than one, or cannot search this network. |
| Grey | **Standby** | Nothing is talking to the camera at the moment. |
| Red | **Check connection** | The last operation failed. |

The Windows app checks when it starts and whenever you use the camera; it does not poll in between.

On Android Beamly rechecks at an interval you choose in **Settings → Connection check** (every 2 minutes by default), immediately when the camera's Wi-Fi is joined or lost, and whenever you use the camera.
