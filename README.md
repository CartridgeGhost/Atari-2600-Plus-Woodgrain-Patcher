# Atari 2600+ patcher USB v1.2.21 

I want to be honest upfront!

This is my 100% AI slop work, resting on top of other people's work. I'm no genius, I've no real clue how it all works, but I am more than old enough to remember the 2600 the first time around. 

Since hiretsume's v1.2 patcher, sadly wouldn't work for me and I just wanted to be able to play games from USB on my Atari 2600+ woodgrain, I played around with ChatGPT to make it work, and change how the settings menu and couch system worked a bit.

I personally use two Atari CX78+ Wireless Gamepads.

If it wasn't for hiretsume's work, along with Spannernick's work, to help shape the firmware 2.0.1.7 from the fine people over at AtariAge, I wouldn't have been able to convice ChatGPT to do what I wanted.

If you're for or against AI slop, all I can say is, it's not bricked my console, and I can play games from 2600, 5200 and 7800 from a USB stick stuck into the back of the 2600+. There's no need at all, to open up the console.

If you brick your console, that's on your head for trusting a stranger on the Internet. Though in most cases you should be able get back to stock v2.0.1.7 just fine by flashing as normal.

Follow hiretsume's guide how to install python, and how to flash. I've personally found that when using the app to flash in Windows, just follow the on screen guide, and do what it tells you to do, but listening out for USB connect/disconnect sounds, and and not holding the switches any longer than needed. If you hear a "be-ding", you've held the switches long enough.

## TL;DR – Controls

### USB Menu

| Control | Action |
| --- | --- |
| Up / Down | Navigate games and folders |
| Left / Right | Skip pages |
| Fire | Open folder or launch game |
| `..` | Go back one folder |
| Up + Fire | *At the top folder of the roon this* Open settings |
| SELECT | Launch cartridge |
| RESET | Open settings |
| Reboot Console | Press Fire twice to confirm |

### Startup

| Control | Action |
| --- | --- |
| Cartridge Priority enabled | Automatically boot an inserted cartridge |
| Hold any Fire button or SELECT | Bypass cartridge priority and open USB menu |

### In-Game

| Control | Action |
| --- | --- |
| Hold SELECT + RESET for 2 seconds | Return to USB menu during USB gameplay |
| Hold Fire 1 for 3 seconds with stick centred | Open Pause when Couch Compliant is enabled |
| Up / Down | Navigate pause menu |
| Fire | Confirm selection |

Either controller can operate the pause menu.

### Couch Compliant Settings

| Setting | Action |
| --- | --- |
| Disabled | No pause shortcut |
| P1 | Player 1 only |
| P2 | Player 2 only |
| P1 or P2 | Either player independently |
| P1 and P2 | Both players simultaneously for 3 seconds |

### Atari 5200

| Control | Action |
| --- | --- |
| Fire 1 / Fire 2 | Primary and secondary triggers |
| SELECT + Fire | Secondary trigger on a one-button joystick |
| Tap SELECT | Show or hide virtual keypad |
| Hold SELECT for 1 second | Pause where supported |
| RESET | START |
| Player 1 | Operates the virtual keypad |


-----
The following is AI slop as well!
-----

This is a standalone Python patcher for the **original woodgrain Atari 2600+** running **2.0.1.7**. Browse games by folder, view box art and launch Atari 2600, 5200 and 7800 games from a FAT32 USB drive.

This community release builds on [hiretsume’s original v1.2 patcher](https://github.com/hiretsume/Atari-7800-Patcher/commit/6b5ebabcff35cddff618a8635879d964007229c0). The script includes the USB menu payload, so you only need the standalone script and a clean firmware image.

> [!WARNING]
> Use only with the original woodgrain 2600+ and the exact firmware listed below. **The Pac-Man Edition, 7800+ and `r` firmware are unsupported. Flashing modified firmware can leave the console unusable. Recovery is unverified. Keep a separate copy of the original updater and firmware.**

## What's changed since v1.2.1

- **Settings from either controller** — Hold **Up** and press **Fire** in the USB browser on your very top folder at the root. Either player can change the settings. Choose **Save Changes** to keep them or **Cancel** to return to the browser.
- **Cartridge Priority** — Enable it to start an inserted cartridge automatically. Leave it disabled to open the USB browser first.
- **Skip the cartridge once** — Hold **any Fire button** on either controller or the console's **SELECT** switch while powering on. Release it when the USB browser appears. Your Cartridge Priority setting stays the same.
- **Couch Compliant** — Choose who can pause. Centre the stick or release the D-pad and hold **Fire 1 for three seconds**. A one-button 2600 joystick works too.
- **Pause cartridge games** — Leave the USB drive connected to use the same pause menu with standard 2600 and 7800 cartridges.
- **Reboot Console** — At the bottom of the USB drive's root folder, press **Fire** on **Reboot Console**, then press **Fire** again to confirm. Move away to cancel.

## What changed from v1.2 to v1.2.1

- The console checks for USB storage at boot and opens the browser automatically when it finds a compatible drive.
- The browser shows folders, matching cover art and a `..` entry to go up one level. It hides `FOUND.000` at the root.
- The console switches open settings or start a cartridge directly from the browser.
- The pause menu lets you use Game Select, reset a game or return to the USB browser from your controller.
- Atari 5200 support includes an on-screen keypad and a built-in replacement OS.

## Build the firmware

You need Python 3, the standalone patcher and the clean Atari firmware. The script uses only the Python standard library. It does not download firmware or flash the console.

1. Make a new working folder. Copy the **clean** firmware into it as `Atari_Firmware.img`.
2. Save the standalone script as `patch_2600plus_v1.2.21.py` in the same folder.
3. Open a terminal in that folder and run the command for your system.

**Windows PowerShell**

```powershell
py -3 .\patch_2600plus_v1.2.21.py .\Atari_Firmware.img
```

**Linux or macOS**

```bash
python3 ./patch_2600plus_v1.2.21.py ./Atari_Firmware.img
```

The script checks the input, creates `Atari_2600_USB_MENU_v1.2.21.img` in the same folder and checks the saved result. It refuses to overwrite an existing output file. Always start from clean firmware, including when upgrading from an earlier patch.

### Verify the image

| File | SHA-256 |
| --- | --- |
| Clean 2.0.1.7 non-r input | `94354a6be3683a2ecd3283ee520dca7853730853fee89a7af546eb78dcf69f65` |
| Patched v1.2.21 output | `f26c9044fa63b4f1b71c81498057d0c33b4bb70c0c8910f474e7dee24f73d3c9` |

To check both files in PowerShell, run

```powershell
Get-FileHash -Algorithm SHA256 -Path .\*.img | Format-List Path,Hash
```

**Stop if either hash differs.** A matching hash confirms the file contents. It cannot guarantee a successful flash or recovery.

### Install

**Windows installation**

1) Download the official firmware installer 2.0.1.7 from Atari age.
2) Extract the .exe you downloaded.
3) Install Python 3.
4) Copy the python script to the extracted folder.
5) Open terminal or cmd in the folder where the firmware and script are
6) Run `py -3 .\patch_2600plus_v1.2.21.py .\Atari_Firmware.img` and verify the output against the SHA-256 above.
7) Rename "Atari_Firmware.img" to "Atari_Firmware_original.img" and rename "Atari_2600_USB_MENU_v1.2.21.img" to "Atari_Firmware.img"
8) Run the updater exe in the folder and update the console like normal
9) Setup your usb and plug it all in.

Basically the same for Mac and Linux, just learn how to install python.

Use a separate working copy of Atari’s matching original 2600+ updater. If the updater expects `firmware/Atari_Firmware.img`, rename the old img file, and put a copy of the verified patched image there as Atari_Firmware.img. Follow the instructions supplied with that updater. Keep the clean original elsewhere.

The USB games drive does not need the Python script, firmware IMG or emulator files. The patcher leaves `Dumper_Firmware.bin` unchanged.

## Prepare the USB drive

You'll most likely need a USB-A to micro-USB power cable, a micro-USB OTG adapter and a micro2c USB adapter. Sadly USB-C OTG adapters don't seem to work with this console. I personally tried two different USB-C OTG adatpers, and they didn't supply power to the console.

Use a writable FAT32 drive and uncompressed cartridge dumps. Folder names are optional.

| System | File extensions |
| --- | --- |
| Atari 2600 | `.a26`, `.bin` |
| Atari 5200 | `.a52` |
| Atari 7800 | `.a78` |

The browser treats every `.bin` as a 2600 game. Changing a file extension does not convert a ROM.

Example files, with paths relative to the drive root

```text
2600/folder.png
2600/Adventure Games/Example (USA).a26
2600/Adventure Games/Example (USA).png
5200/Example.a52
5200/Example.jpg
7800/Example.a78
7800/Example.png
```

Place artwork beside the ROM and match its filename up to the extension, including punctuation and region tags. The browser checks PNG, JPG and JPEG in that order. Use `folder.png` inside a folder for its cover. Artwork is optional.

Connect the drive through a USB-C host adapter that also supplies power to the console. For the first test, remove the cartridge, connect the drive before powering on and try one known-good game.

## USB browser controls

| Control | Action |
| --- | --- |
| Up / Down | Move through the list |
| Left / Right | Move by page |
| Fire | Open a folder or launch a game |
| Fire on `..` | Go up one folder |
| Console SELECT | Launch the inserted cartridge |
| Hold Up and press Fire | Open settings from either controller |
| Console RESET | Open settings. Save Changes or Cancel returns to the browser |
| Fire on Reboot Console | Press Fire again to confirm, or move away to cancel. Root folder only. |

During a USB game, hold the **console SELECT and RESET switches together for about two seconds** to exit. Release both when the picture goes black. The browser tries to restore your previous selection.

## Cartridge Priority and Reboot Console

In the USB browser, hold **Up** and press **Fire** on the very top folder at the root, or tap **RESET** on the console. Set **Cartridge Priority** and choose **Save Changes**.

- **Disabled** (default) — Start in the USB browser. Press **SELECT** to play an inserted cartridge.
- **Enabled** — Start the cartridge automatically. With no cartridge inserted, the USB browser opens.
- **Restart the cartridge from the couch** — Choose **Return to USB Menu** from Pause. Select `..` until you're at the root of the drive, then choose **Reboot Console** and press **Fire** again. Leave the cartridge and writable FAT32 drive connected.

On restart, the console requests a fresh cartridge read first. If the reader reports that it has already supplied the game, the console can use a temporary copy for that reboot. A fresh read always takes priority. Switch the console off before changing cartridges.

The temporary files `.u26-reboot.dat` and `.u26-reboot.once` stay out of the games list. The console normally removes them during the next startup.

## Couch Compliant and the pause menu

Open **Settings**, choose a **Couch Compliant** mode and select **Save Changes**. This replaces the two-button circle gesture from v1.2.1.

- **Disabled** (default) — Turn off the pause shortcut.
- **P1** — Only Player 1 can open Pause.
- **P2** — Only Player 2 can open Pause.
- **P1 or P2** — Either player can open Pause independently.
- **P1 and P2** — Both players must hold Fire 1 together with both sticks centred for three full seconds.

1. During a game, centre the joystick or release the D-pad.
2. Hold **Fire 1** for **three seconds**. On a one-button joystick, use its only Fire button.
3. When **PAUSED** appears, release the controls on both controllers. Either player can move **Up/Down** and press **Fire** to confirm, regardless of who opened Pause.

| Option | Effect |
| --- | --- |
| **Resume Game** | Continue playing. This is highlighted every time the menu opens. |
| **Game Select** | Send one SELECT press to a 2600 or 7800 game, then resume. |
| **Show Keypad** | Replace Game Select on the 5200 with the on-screen keypad. This menu is controlled only by Player 1 |
| **Game Reset** | Send the system’s RESET input. The game determines what happens. |
| **Return to USB Menu** | Close the game and return to the browser. No automatic save state is created. |

**Up + Fire** opens settings in the USB browser only. During a game, use **Game Select** or **Game Reset** in the pause menu.

Game Select can cycle variations in games that support the console switch. Multicarts that depend on other hardware or unsupported banking schemes may still fail.

## Atari 5200 controls

These controls apply to USB games. Physical 5200 cartridges are unsupported.

| First controller or console input | Action |
| --- | --- |
| Stick or D-pad | Digital movement |
| Fire | First trigger |
| Second fire button on a compatible two-button pad | Second trigger |
| Hold console SELECT, then press Fire | Second trigger on a single-button stick |
| Tap console SELECT | Show or hide the keypad on release |
| Hold console SELECT alone for about 1 second | Pause on release where supported |
| Console RESET | START |

On the keypad, move to a key and press Fire. Hold Fire to hold the key. START, PAUSE and RESET close the keypad on release. Numbers, `*` and `#` leave it open. Close the keypad before using the physical shortcuts.

Digital directions cannot reproduce the full range of an analogue 5200 joystick. Compatibility varies by game and controller. So, basically play games that are digital gamepad happy.

## Troubleshooting

| Symptom | What to check |
| --- | --- |
| No Game Detected | Check power, USB data connectivity, FAT32 formatting and the absence of `usbmenu.off`. USB activity alone cannot confirm a mount. |
| Flat list with no folders or covers | Remove `u26.list` if present. The legacy fallback list has no artwork or 5200 support and may appear if the folder browser fails to start. |
| Missing artwork | Check the folder, filename stem, punctuation and image extension. Try a smaller PNG. |
| Game returns to the browser | Try a known-good uncompressed dump with the correct extension. Inspect the latest game launch in the log. |
| Pause menu does not open | Check the saved Couch Compliant mode, leave the USB drive connected and make sure `u26.stock` is absent. Centre the stick and hold Fire 1 for three seconds on the selected controller or controllers. |
| Output file already exists | Move the earlier output elsewhere or use a fresh working folder. |

For cartridge-only startup, disconnect the drive or create an empty `usbmenu.off` file at its root. Remove the file to restore USB startup.

### Reporting an issue

USB logging is off by default. To enable it, create an empty file named `debug.on` in the root of the USB drive before powering on. Remove it before the next boot to disable logging again. Existing logs are left untouched.

After exiting the game with logging enabled, look for `U26BOOT.LOG` at the root of the writable USB drive. Include the console model, controller and port, ROM extension, steps to reproduce and what appeared on the TV. Review the logs for personal usage only.

- **Startup and drive detection** — Find the latest `U26 MENU` header and mount information.
- **Browser** — Check for `BROWSER ready` and `MENU selected`.
- **Game launch** — Check `GAME verified`, `GAME starting` and `GAME exit`. A successful exit code alone cannot confirm playable video or audio.
- **Pause menu** — Check for `Couch Compliant on`, `P2 controls` and `P2 choice`.

Don't bother reporting to me - this is a one off account just to get the ball rolling! I'm washing my hands of it. As I've already said, this is 100% AI slop from my side. It plays the way I want it to play.

## Testing and credits

This build was reported working on an original woodgrain 2600+.

- [hiretsume’s Atari-7800-Patcher](https://github.com/hiretsume/Atari-7800-Patcher/commit/6b5ebabcff35cddff618a8635879d964007229c0) supplied the original v1.2 patcher and `2600plus-usbmenu-3` menu payload.
- [Spannernick's PCUAE’s original 2600+ boot notes](https://thec64community.online/thread/1658/pcuae-atari2600-plus) informed the USB startup design.

This is an independent community modification. Supply your own clean firmware, game dumps. Please keep firmware images, commercial ROMs and BIOS dumps out of public issues and pull requests.

I'm happy for anyone to do what they want with this code. I just hope for a little credit for making some AI slop, that actully "works?".
