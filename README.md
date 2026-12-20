# Drive Assistant

**Drive Assistant** is a small, round display for your car dashboard or bike
handlebar that shows **Google Maps turn-by-turn navigation** coming from your
Android phone — the maneuver icon, the distance and the street name. It also
has a music screen where you can see what's playing and skip tracks or
pause, right from the display.

Your phone does the navigating; Drive Assistant just shows it. That means:

- **Your phone can stay in your pocket or bag** — screen off, out of the sun,
  nothing to fall off the handlebar.
- **Saves phone battery.** The phone only provides GPS and the navigation
  data; its display stays dark. Much longer riding/driving time without
  charging.
- **Small, cheap and practical.** The whole device is built from one
  inexpensive ready-made board — no soldering, no wiring.
- **Open source.** Because the community can keep it up to date, it won't be
  discontinued by a business decision. Feedback, wishes and ideas are very
  welcome — just open an issue here on GitHub.

🌐 **Project website: [getdriveassistant.com](https://getdriveassistant.com)** —
the easiest place to start: what the device is, which boards are supported
and a step-by-step build guide.

This repository contains the **device firmware**. The companion **Android
app** lives in its own repository:
**[Drive-assistant-android-app](https://github.com/DEMP1993/Drive-assistant-android-app)**.

> **Honest note:** Google Maps has no official interface for live navigation
> data. The companion Android app reads the ongoing Maps *notification* and
> interprets it. This works well, but can depend on the Maps version and
> language — and it means **iOS is not supported**, Android only.

## What it does

- **Navigation screen** — shows the *original* Google Maps maneuver symbol
  (roundabouts and all), the distance to the turn and the street name.
- **Music screen** — current title and artist, with touch buttons for
  play/pause and next/previous track.
- **Simple touch controls** — swipe to switch between screens, tap to turn
  the backlight on/off (e.g. dark at night), long-press to switch the
  display off.
- **Takes care of itself** — a wait screen while your phone isn't connected,
  a "navigation ended" confirmation when you arrive, and automatic deep
  sleep after 10 minutes of no connection and no touch. A tap wakes it up.

## What you need

| Part | Note |
|------|------|
| **ESP32-2424S012** board | Ready-made board: ESP32-C3 with a round 1.28″ touch display already attached. Inexpensive and easy to find online (AliExpress & co.). |
| USB-C cable | For flashing (and for power in the car) |
| Android phone | With Google Maps; the companion app connects it to the display |

That's the whole parts list — display, processor and touch are one board,
nothing to wire up. A case is optional (3D-printable designs are planned,
see roadmap).

**Known limitation:** the battery level is not shown on this board. Its
charger chip (IP5306) is the variant without an I²C connection, so the
firmware cannot read the level; the status screen shows "Battery n/a (USB)".
A battery indicator is planned for our own next board.

## Build it: flash the firmware

You only do this once, using the free Arduino IDE (an illustrated version of
this guide is on the website:
[getdriveassistant.com/build.html](https://getdriveassistant.com/build.html)):

1. Install the [Arduino IDE](https://www.arduino.cc/en/software).
2. In the **Boards Manager**, install **esp32 by Espressif**.
3. In the **Library Manager**, install:
   - **NimBLE-Arduino** by h2zero (version 2.x)
   - **GFX Library for Arduino** by Moononournation
4. Open `esp32-firmware/esp32-firmware.ino` from this repository.
5. Select the board **"ESP32C3 Dev Module"** and set
   **USB CDC On Boot: "Enabled"**.
6. Connect the board via USB, select its COM port, and click **Upload**.

The display now shows a wait screen — it's advertising itself as
"Drive Assistant" and waiting for your phone. (All pins in the sketch are
already set correctly for the ESP32-2424S012 board.)

> If the board seems to have no COM port later on: it's probably in deep
> sleep — tap the display to wake it, then it reappears.

## Connect your phone

Install the companion
**[Drive Assistant Android app](https://github.com/DEMP1993/Drive-assistant-android-app)**
(build instructions are in that repository; a Play Store release is planned
— see roadmap). The app guides you through three steps:

1. **Allow notification access** — needed so the app can read the Google
   Maps navigation notification.
2. **Connect the display** — one button scans for "Drive Assistant" and
   connects. A test packet lets you check everything works before you drive.
3. **Start navigating in Google Maps** — as soon as Maps navigates, the
   arrow, distance and street appear on the display. Music shows up on the
   music screen automatically.

## What's coming (roadmap)

This is just the beginning — today's off-the-shelf board and the Google
Maps integration are the starting point, not the destination. The vision:
hardware built specifically for the job, and one display that speaks to
many apps. Coming up:

- **A custom PCB and a DIY kit** — the next generation of the device,
  designed from the ground up
- **A rugged case with four physical buttons** — ready for every ride
- **The companion app on the Play Store** — set up in seconds
- **More app integrations** — one display, many apps

The roadmap is kept up to date on the website:
[getdriveassistant.com](https://getdriveassistant.com#roadmap). Wishes and
suggestions for any of this: open a GitHub issue!

## For developers

The phone↔display communication is a small, documented BLE protocol — see
[PROTOCOL.md](PROTOCOL.md). In short: the phone writes strings like
`turn-right|200 m|Main Street` plus a tiny bitmap of the maneuver icon; the
display sends media-button presses back. The firmware is a single Arduino
sketch in `esp32-firmware/`.

## License

Copyright (c) 2026 Marius Pöhler.

This project is **source-available** under the
[PolyForm Noncommercial License 1.0.0](LICENSE.md): you may use, modify and
share it freely for **personal and other noncommercial purposes** — building
one for yourself or your friends is exactly what it's for.
**Commercial use requires a separate license** — contact
<info@getdriveassistant.com>.

Third-party components:

- `FreeSans*.h` font headers are derived from **GNU FreeFont** (converted
  with the Adafruit-GFX `fontconvert` tool) and remain under their original
  license (GPLv3 with font-embedding exception). They are *not* covered by
  the PolyForm license above.
- NimBLE-Arduino and GFX Library for Arduino are installed separately via
  the Library Manager and keep their own licenses.

This project is not affiliated with or endorsed by Google. "Google Maps" is
a trademark of Google LLC.
