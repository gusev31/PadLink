# PadLink Universal

**Use a Bluetooth gamepad on a gaming PC without Bluetooth.** Pair the controller with a spare Windows laptop. PadLink sends the inputs over your local network while the gaming PC runs the game. Even an older laptop can act as the sender.

[**Download PadLink Universal for Windows x64**](https://github.com/gusev31/PadLink/releases/latest/download/PadLink-Windows-x64.zip) · [Release history](https://github.com/gusev31/PadLink/releases)

**Gamepad → Bluetooth → Windows laptop → LAN → Gaming PC**

## Quick start

Use the same `PadLink.exe` on both computers. Both need 64-bit Windows and access to the same trusted local network. If you are upgrading from 1.0, choose **Exit** in the tray on both devices before opening Universal.

1. **Gaming PC** — Install [ViGEmBus](https://github.com/nefarius/ViGEmBus/releases) if needed. The virtual controller driver is a separate dependency. Start PadLink, choose **Receiver** and open **Code and QR**. Leave this window open during pairing.
2. **Laptop** — Connect your controller. For a DualShock 4, hold **SHARE + PS** until the light flashes, then select **Wireless Controller** in Bluetooth settings. Start PadLink and choose **Sender**.
3. **Pair the devices** using one of the methods below. Allow PadLink on private networks if Windows asks.
4. **Check the live preview** and select Xbox 360 or DualShock 4 emulation on the receiver. Start a compatible game, including one outside Steam.

## Pairing options

| Method | On the sender |
| --- | --- |
| IP | Select a discovered PC or enter the receiver’s IPv4 address. |
| Code | Enter the six digits shown on the receiver. The sender searches the LAN for the matching PC. |
| QR | Scan the receiver’s QR code with a camera or open a PNG saved with **Save QR**. |

For IP and code pairing, compare the verification characters on both screens before selecting **Allow** on the receiver. QR pairing grants access without another approval. Keep the image private. Each invitation works once and expires after three minutes.

PadLink remembers the device role and the last paired PC. Switch roles under **Settings → Device role** or from the system tray. Closing the window keeps PadLink running. Choose **Exit** in the tray to stop it.

## Features

- **Live input** — View button presses, stick movement, trigger pressure and the sender-to-receiver IP route.
- **Game overlay** — Choose an application, position, size and opacity. See battery status and touch points on supported controllers.
- **Stick drift** — Measure raw drift for ten seconds and adjust each stick’s dead zone independently.
- **Controller tests** — Check buttons, triggers, sticks, touchpad coverage and vibration on supported hardware.
- **DualShock 4** — Use the touchpad as a mouse, set light bar color and brightness or switch it off.
- **Languages** — Choose English, Ukrainian or Russian during setup or from the Language menu.

## Connection tips

Use one sender at a time. Ethernet can help reduce latency. If discovery fails, try the IP tab and check guest Wi-Fi isolation and firewall permissions. PadLink uses UDP 43872 for discovery and input, UDP 43873 for touchpad data and TCP 43874 for pairing. Keep these ports closed to the internet.

Battery reporting, touch input, lighting and vibration depend on controller and driver support. Dead zones compensate for unwanted movement without repairing the stick.

## Availability and credits

PadLink is **closed source**. Download the Windows ZIP from Releases. The automatic GitHub source archives contain documentation only. An Android sender is planned for a future release.

**100% of PadLink development was done by Codex Astra 6.3.** Third-party components retain their respective copyrights and licenses. The Windows ZIP includes their notices.
