# Troubleshooting

## Camera refused pairing

*"Camera refused pairing (1). Check camera registration."*

The camera does not recognise this Beamly installation for the connection in use. The 80D registers each connection set (home Wi-Fi, Easy connection) separately, so Beamly may be registered for one but not the other.

- On the camera, register a new smartphone connection for the way you are connecting now (see [Registering Beamly on the camera](Connecting-the-camera#registering-beamly-on-the-camera)) and approve **Beamly** when asked.
- Close Canon Camera Connect or EOS Utility: the camera accepts one client at a time.

## Beamly cannot find the camera

- Wake the camera and make sure it shows the **Connect to smartphone** waiting screen. The camera stops Wi-Fi after a while to save power.
- On home Wi-Fi, some routers block the discovery messages. Enter the camera's IP address by hand in **Settings** (find it in your router's device list) and press **Save**.
- Check the camera and Beamly are on the same network and that the router's client isolation or guest mode is off.
- On the camera's own network, confirm the phone is actually joined to it: the **Camera Wi-Fi (direct)** panel shows the state.

## The phone keeps leaving the camera's Wi-Fi

Android leaves Wi-Fi networks that have no internet. Join the camera's network **from Beamly** (**Settings → Camera Wi-Fi (direct) → Join camera Wi-Fi**) rather than from Android's Wi-Fi settings: Beamly then holds the network and rejoins it if it drops. See [Connecting the camera](Connecting-the-camera#cameras-own-network-easy-connection).

If it still drops, look at the camera: if it has left the waiting screen or turned Wi-Fi off, it ended the connection itself (often an auto power-off). Wake it and reconnect.

## I can't find the Easy connection password

The 80D shows it only when you **edit the connection's settings** on the camera, not on the connection screen. See [Finding the camera's password](Connecting-the-camera#finding-the-cameras-password-easy-connection).

## The connection dot is red (or says *Camera not found*)

The camera did not answer. Wake the camera and return it to the waiting screen. On Android the dot turns green at the next check, or straight away when you scan or download. On Windows choose **Settings → Discover**, or press **Info** or **Download**. See [The connection dot](Connecting-the-camera#the-connection-dot) for what each colour and status means.

## A download stopped part-way

Press **Download** again. Files already saved are kept; the interrupted file is discarded and copied again from the start. Nothing in the archive is overwritten.

## RAW files don't show in my gallery

They are saved; many gallery apps simply don't display `.CR2` files. Use a RAW-capable app, or save to a folder instead of the gallery.

## Reporting a problem

Open an issue on GitHub with your camera model, the exact message, what the camera's screen shows, and how you are connecting (home Wi-Fi, hotspot, or Easy connection).
