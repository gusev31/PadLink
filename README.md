# PadLink

**Use a Bluetooth gamepad on a Windows PC that has no Bluetooth adapter.** Pair the controller with a spare Windows laptop and let PadLink send the inputs over your local network. The laptop only handles controller input, so even an older machine can help. Your gaming PC runs the game.

[**Download PadLink for Windows x64**](https://github.com/gusev31/PadLink/releases/latest/download/PadLink-Windows-x64.zip) · [All releases](https://github.com/gusev31/PadLink/releases)

## How it works

**Gamepad → Bluetooth → Windows laptop → LAN → Gaming PC**

PadLink creates a virtual Xbox 360 or DualShock 4 controller on the gaming PC. It works with compatible Windows games, including games launched outside Steam. No video streaming or Steam Link session is required.

## Quick start

1. Extract the ZIP. Put the **Receiver** folder on your gaming PC and the **Sender** folder on the laptop. Both machines need 64-bit Windows and access to the same trusted local network.
2. Install [ViGEmBus](https://github.com/nefarius/ViGEmBus/releases) on the gaming PC if needed. The driver is a separate dependency. Keep `ViGEmClient.dll` next to `PadLink-PC.exe`.
3. Run `PadLink-PC.exe` and allow the app on private networks if Windows asks. Open **Settings → Network devices** to see the pairing code and local IP addresses.
4. Pair your gamepad with the laptop. For a DualShock 4, hold **SHARE + PS** until the light flashes, then select **Wireless Controller** in Bluetooth settings.
5. Run `PadLink-Sender.exe`. Select your PC from the list or enter its IPv4 address manually. Enter the 16-character pairing code. The sender remembers the last connection.
6. Check the live controller preview before opening your game. Choose Xbox 360 or DualShock 4 emulation in the receiver settings to match your game.

## Features

| Feature | What you can do |
| --- | --- |
| LAN connection | Discover nearby receivers, see which are busy, enter an IP manually and reconnect from the tray. |
| Live input | See buttons, sticks, trigger pressure and the sender-to-receiver IP route. |
| Game overlay | Choose a game, position, size and opacity. Show battery status and touch points when available. |
| Stick drift | Measure raw drift for 10 seconds, then adjust a separate dead zone for each stick. |
| Controller tests | Check buttons, stick movement, triggers, touchpad coverage and vibration on supported hardware. |
| DualShock 4 | Toggle touchpad mouse control, change the light bar color and brightness or turn it off. |
| Languages | Choose English, Ukrainian or Russian independently in each app. |

The receiver offers **Settings → Language**. On the sender, use the language selector during setup or right-click its tray icon. Changing the language in a running app restarts it. Closing either main window keeps the app in the system tray. Select **Exit** to stop it.

## Connection tips

- Use Ethernet where possible to reduce latency. Use one active sender at a time.
- If discovery fails, check guest Wi-Fi isolation and the Windows firewall. PadLink uses UDP 43872 for discovery and controller input and UDP 43873 for touchpad data.
- Keep your pairing code private. Use PadLink on a trusted LAN and keep both ports closed to the internet.
- Battery reporting, touch input, lighting and vibration depend on the controller, connection and driver. Dead zones compensate for unwanted input without repairing the stick.

## Availability and credits

This is a **closed-source** distribution. The Windows release includes the compiled receiver, sender, client library and third-party notices. An **Android sender is coming soon**.

**100% of PadLink development was done by Codex Astra 6.3.** Third-party components retain their respective copyrights and licenses.
