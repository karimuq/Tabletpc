
<img width="256" height="256" alt="icon" src="https://github.com/user-attachments/assets/dd5232a4-cc9e-4886-a325-2f53a65dd777" />

# TabletPC — Android Tablet Remote for Windows PC

Use your Android tablet as a wireless graphics tablet and remote desktop for your Windows PC.
See your PC screen on the tablet, move the mouse with touch, tap and draw with your stylus, and type from the on-screen keyboard.
No account and no cloud needed. Everything runs only between your own PC and your own tablet, over USB or your home Wi-Fi.

## Download

| File | For | What it does |
|---|---|---|
| `TabletPC.exe` | Windows PC | The PC host. Run it, then connect the tablet. |
| `TabletPC.apk` | Android tablet | The tablet app. Install it, then open it. |

## How to use

1. Run `TabletPC.exe` on the PC. The PC Host window opens and shows **Connected** or **Ready — waiting for tablet**.
2. Install `TabletPC.apk` on the tablet and open it.
3. On USB: connect the tablet with a cable and turn on USB Debugging. The app connects on its own.
   On Wi-Fi: scan the QR code in the PC Host window, or type the address shown there in the tablet browser.
4. Done. Your PC screen streams to the tablet. Touch, stylus, and keyboard control your PC.
5. To end a session, press **Disconnect** in the PC Host window or in the tablet app.

## Features

- Live PC screen on the tablet with mouse and keyboard control.
- Touch and stylus input, including pen pressure and tilt where supported, plus palm rejection.
- On-screen keyboard, Ctrl / Shift / Alt / Space keys, Undo and Redo gestures.
- Settings on both sides: frame rate (30 / 60 / 90 / 120 FPS), stream quality, screen scale, HUD theme and opacity, auto-hide bars.
- PC Host window shows connection state, live FPS, display size, uptime, and USB ADB state. Settings changed on the PC apply at once.
- Works over USB (ADB) or Wi-Fi. No account, no tracking, no data leaves your home network.

## Requirements

- Windows 10 or 11 PC.
- Android tablet with Android 5.0 or newer.
- USB cable and USB Debugging on, for USB mode. For Wi-Fi mode, both devices on the same network.
- Android Platform Tools (ADB) on the PC for USB mode. See: https://developer.android.com/studio/releases/platform-tools

## Terms and license

By using TabletPC you agree to the Terms of Service in the app (see **Terms of Service** in the tablet app or the PC Host window).

**License:** proprietary. All rights reserved. The source code is not open source and is not published here.
You may use the official app files on your own devices. Third-party parts are open source under their own licenses.

## Troubleshooting

- **App says Disconnected:** make sure the PC Host window is open and shows Ready. On USB, check the cable and USB Debugging.
- **Screen is black:** press Connect in the tablet app and wait a few seconds.
- **Laggy picture:** lower Stream Quality or Screen Scale in Settings, or use USB instead of Wi-Fi.
