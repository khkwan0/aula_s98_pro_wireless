# AULA S98 Pro Wireless Companion

Native macOS app for the **AULA S98 Pro Wireless** mechanical keyboard. Sync the TFT LCD clock, upload custom GIFs, set RGB lighting, remap keys, and edit macros — on the Mac, with no Windows VM and no vendor account.

[**Download the DMG**](https://github.com/khkwan0/aula_s98_pro_wireless/releases/latest) · [**Product site**](https://nitroxstudios.com/aula/) · [**Privacy**](https://nitroxstudios.com/aula/privacy.html)

**Unofficial.** A community project. Not made by, affiliated with, or endorsed by AULA.

## Why it exists

AULA's configuration software for the S98 Pro is Windows-only. On a Mac that meant a virtual machine just to set the clock, change a lighting mode, or put a GIF on the screen.

This companion talks to the keyboard over USB from a Flutter desktop app. After a sync, the keyboard keeps clock, lighting, remaps, and LCD content on the device, including when you switch back to the 2.4 GHz wireless dongle for typing.

- **Native on macOS.** Desktop app in `aula_desktop/`. No runtime account, no cloud.
- **The screen is a first-class feature.** 240×135 TFT, system clock, and GIF upload (RGB565, up to 120 frames).
- **Local only.** Key handling stays in memory. Nothing is uploaded.

## What it does

| | |
|---|---|
| **LCD clock** | Write the Mac's date and time to the keyboard screen. |
| **GIF and image upload** | Convert animations and push them to the 240×135 display. |
| **20 lighting modes** | Off through Shuttle: colour, brightness, speed, and direction. |
| **Key remaps** | Change the layout on the device without rewriting firmware. |
| **Macros** | Build and assign macros locally. |
| **Media knob** | Volume and system controls that behave on macOS. |
| **Command line** | Node HID tool in this repo for clock, RGB, and LCD uploads. |

### Screenshots

<p align="center">
  <a href="aula_desktop/macos/ScreenShots/screen_0.png">
    <img src="aula_desktop/macos/ScreenShots/screen_0.png" width="250" alt="AULA S98 Pro Companion home screen on macOS, keyboard connected" />
  </a>
  <a href="aula_desktop/macos/ScreenShots/screen_1.png">
    <img src="aula_desktop/macos/ScreenShots/screen_1.png" width="250" alt="LCD clock sync for the AULA S98 Pro Wireless screen" />
  </a>
  <a href="aula_desktop/macos/ScreenShots/screen_2.png">
    <img src="aula_desktop/macos/ScreenShots/screen_2.png" width="250" alt="RGB lighting modes and color wheel for the AULA S98 Pro" />
  </a>
</p>

<p align="center">
  <a href="aula_desktop/macos/ScreenShots/screen_3.png">
    <img src="aula_desktop/macos/ScreenShots/screen_3.png" width="250" alt="Key remap editor for the AULA S98 Pro on macOS" />
  </a>
  <a href="aula_desktop/macos/ScreenShots/screen_4.png">
    <img src="aula_desktop/macos/ScreenShots/screen_4.png" width="250" alt="Macro editor in the AULA S98 Pro Wireless companion" />
  </a>
  <a href="aula_desktop/macos/ScreenShots/screen_5.png">
    <img src="aula_desktop/macos/ScreenShots/screen_5.png" width="250" alt="Custom GIF upload to the AULA S98 Pro 240 by 135 LCD" />
  </a>
</p>

## Install

macOS, keyboard connected **by USB cable**. Bluetooth and the 2.4 GHz dongle do not expose the settings channel this app uses. Close AULA's own utility while this one is open; only one program can hold the HID interface.

1. Download [AULA.S98.Pro.dmg](https://github.com/khkwan0/aula_s98_pro_wireless/releases/latest) from Releases.
2. Open the disk image and drag the app to Applications.
3. Launch it and connect the keyboard over USB.
4. In **System Settings → Privacy & Security → Input Monitoring**, enable the app. That permission is how macOS lets the app see hardware key events. The app does not record or send keystrokes. Details are in the [privacy policy](https://nitroxstudios.com/aula/privacy.html).

## Build from source

Flutter SDK 3.3 or newer.

```bash
git clone https://github.com/khkwan0/aula_s98_pro_wireless.git
cd aula_s98_pro_wireless/aula_desktop
./setup.sh
flutter run -d macos
```

`hidapi` is vendored under `aula_desktop/native/hidapi/` and bundled at build time. No Homebrew hidapi install.

Release build:

```bash
cd aula_desktop
flutter build macos
```

## Command line

The Node tool in the repo root is the protocol reference the desktop app was ported from. It needs Node.js and `npm install` (uses `node-hid`).

```bash
node index.js clock
node index.js clock 2026-12-25 09:00:00
node index.js light breath 5 3 255 0 128
node index.js light static 5 3 colorful
node index.js off
node index.js modes
node index.js lcd convert animation.gif --output animation.bin
node index.js lcd upload animation.gif --yes
```

| Command | What it writes |
|---|---|
| `clock` | LCD date and time. Omit the argument to use the Mac clock. |
| `light <mode> [brightness] [speed] [r g b \| colorful]` | Backlight. Mode is `0`–`19` or a name (`static`, `breath`, `spectrum`, …). |
| `lcd convert` | GIF → RGB565 `.bin` for the 240×135 panel. |
| `lcd upload` | Push a `.gif` or `.bin` to the screen. Default cap is 120 frames. |
| `off` | Backlight off. |
| `modes` | Print the 20 effect names. |

## What to know before you write to the keyboard

- **Configuration is USB.** Vendor `0x0C45`, product `0x800A`. Typing over the wireless dongle still works after the settings are stored on the keyboard.
- **LCD uploads go to device flash.** A long GIF can take a while. The frame cap exists because oversized uploads have locked the panel on this hardware.
- **One owner of the HID device.** Quit the official AULA app first.
- **Tested against this model's protocol.** Other AULA keyboards and other firmware revisions are not the target.

## Privacy

The app runs entirely on your Mac. It does not create an account, and it does not send keystrokes, device identifiers, or usage data anywhere.

Input Monitoring is required for key remaps and macros. Processing stays in memory. The full policy, including the effective date, is published at [nitroxstudios.com/aula/privacy.html](https://nitroxstudios.com/aula/privacy.html). Questions: [open an issue](https://github.com/khkwan0/aula_s98_pro_wireless/issues).

## For developers

| Path | Role |
|---|---|
| `aula_desktop/lib/protocol/` | Dart HID protocol: lighting, LCD, clock, remap, macros |
| `aula_desktop/lib/screens/` | Desktop UI |
| `index.js`, `lcd.js` | Original Node reference implementation |
| `www/` | Marketing site deployed to [nitroxstudios.com/aula/](https://nitroxstudios.com/aula/) |

USB report size is 64 bytes. The LCD interface is usage page `0xFF68`, 240×135, RGB565, 120 frames max unless `--force` is passed on the CLI.

## Licence

[MIT](LICENSE). AULA and S98 Pro are trademarks of their owner. The names are used here only to say which keyboard this works with.
