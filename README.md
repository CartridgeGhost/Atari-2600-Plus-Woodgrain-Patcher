# Atari 2600+ patcher USB v1.2.1 

I want to be honest upfront!

This is my 100% AI slop work, resting on top of other people's work. I'm no genius, I've no real clue how it all works, but I am more than old enough to remember the 2600 the first time around. 

Since hiretsume's v1.2 patcher, sadly wouldn't work for me and I just wanted to be able to play games from USB on my Atari 2600+ woodgrain, I played around with ChatGPT to make it work, and change how the settings menu and couch system worked a bit.

I personally use two Atari CX78+ Wireless Gamepads.

If it wasn't for hiretsume's work, along with Spannernick's work, to help shape the firmware 2.0.1.7 from the fine people over at AtariAge, I wouldn't have been able to convice ChatGPT to do what I wanted.

If you're for or against AI slop, all I can say is, it's not bricked my console, and I can play games from 2600, 5200 and 7800 from a USB stick stuck into the back of the 2600+. There's no need at all, to open up the console.

If you brick your console, that's on your head for trusting a stranger on the Internet. Though in most cases you should be able get back to stock v2.0.1.7 just fine by flashing as normal.

Follow hiretsume's guide how to install python, and how to flash. I've personally found that when using the app to flash in Windows, just follow the on screen guide, and do what it tells you to do, but listening out for USB connect/disconnect sounds, and and not holding the switches any longer than needed. If you hear a "be-ding", you've held the switches long enough.

The following is AI slop as well!

-----

This is a standalone Python patcher for the **original woodgrain Atari 2600+** running **2.0.1.7**. Browse games by folder, view box art and launch Atari 2600, 5200 and 7800 games from a FAT32 USB drive.

This community release builds on [hiretsume’s original v1.2 patcher](https://github.com/hiretsume/Atari-7800-Patcher/commit/6b5ebabcff35cddff618a8635879d964007229c0). The script includes the USB menu payload, so you only need the standalone script and a clean firmware image.

> [!WARNING]
> Use only with the original woodgrain 2600+ and the exact firmware listed below. **The Pac-Man Edition, 7800+ and `r` firmware are unsupported. Flashing modified firmware can leave the console unusable. Recovery is unverified. Keep a separate copy of the original updater and firmware.**

## What changed since v1.2

- The console checks for USB storage at boot and opens the browser automatically when it finds a compatible drive.
- The browser shows folders, matching cover art and a `..` entry to go up one level. It hides `FOUND.000` at the root.
- The console switches open settings or start a cartridge directly from the browser.
- An optional Port 2 gesture opens a pause menu while keeping both pads available for normal play.
- Atari 5200 support includes an on-screen keypad and a built-in replacement OS.

## Build the firmware

You need Python 3, the standalone patcher and the clean Atari firmware. The script uses only the Python standard library. It does not download firmware or flash the console.

1. Make a new working folder. Copy the **clean** firmware into it as `Atari_Firmware.img`.
2. Save the standalone script as `patch_2600plus_v1.2.1.py` in the same folder.
3. Open a terminal in that folder and run the command for your system.

**Windows PowerShell**

```powershell
py -3 .\patch_2600plus_v1.2.1.py .\Atari_Firmware.img
```

**Linux or macOS**

```bash
python3 ./patch_2600plus_v1.2.1.py ./Atari_Firmware.img
```

The script checks the input, creates `Atari_2600_USB_MENU_v1.2.1.img` in the same folder and checks the saved result. It refuses to overwrite an existing output file. Always start from clean firmware, including when upgrading from an earlier patch.

### Verify the image

| File | SHA-256 |
| --- | --- |
| Clean 2.0.1.7 non-r input | `94354a6be3683a2ecd3283ee520dca7853730853fee89a7af546eb78dcf69f65` |
| Patched v1.2.1 output | `040b9522500e7288ff4a15d65c3a6039c4f1f7c0590dee13fad864e438758515` |

To check both files in PowerShell, run

```powershell
Get-FileHash -Algorithm SHA256 -Path .\*.img | Format-List Path,Hash
```

**Stop if either hash differs.** A matching hash confirms the file contents. It cannot guarantee a successful flash or recovery.

### Install

How to install for Windows:

1) Download the official firmware installer 2.0.1.7 from Atari age.
2) Extract the .exe you downloaded.
3) Install Python 3 (3.9 is available in the windows store.
4) Copy the python script to the extracted folder.
5) Open terminal or cmd in the folder where the firmware and script are
6) Run "py -3 .\patch_2600plus_v1.2.1.py .\Atari_Firmware.img"
7) Rename "Atari_Firmware.img" to "Atari_Firmware_original.img" and rename "Atari_2600_USB_MENU_v1.2.1.img" to "Atari_Firmware.img"
8) Run the updater exe in the folder and update the console like normal
9) Setup your usb and plug it all in.

Basically the same for Mac and Linux, just learn how to install python.

Use a separate working copy of Atari’s matching original 2600+ updater. If the updater expects `firmware/Atari_Firmware.img`, rename the old img file, and put a copy of the verified patched image there as Atari_Firmware.img. Follow the instructions supplied with that updater. Keep the clean original elsewhere.

The USB games drive does not need the Python script, firmware IMG or emulator files.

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
| Console SELECT | Switch to the cartridge launcher |
| Console RESET | Open settings. Save Changes or Cancel returns to the browser |

During a USB game, hold the **console SELECT and RESET switches together for about two seconds** to exit. Release both when the picture goes black. The browser tries to restore your previous selection.

## Pause menu from Port 2

In the USB browser, tap **RESET**, enable **Couch Compliant** and choose **Save Changes**. It is off by default.

1. Connect a two-button gamepad (7800) to Port 2.
2. During a USB game, hold both fire buttons on that pad.
3. Roll the D-pad through one full clockwise circle within three seconds. For example, press **Up → Right → Down → Left → Up**. Diagonals are fine.
4. When **PAUSED** appears, release the controls on both pads. Use either controller to move Up or Down, then press and release Fire to confirm.

| Option | Effect |
| --- | --- |
| **Resume Game** | Continue playing. This is highlighted every time the menu opens. |
| **Game Select** | Send one SELECT press to a 2600 or 7800 game, then resume. |
| **Show Keypad** | Replace Game Select on the 5200 with the on-screen keypad. This menu is controlled only by Player 1 |
| **Game Reset** | Send the system’s RESET input. The game determines what happens. |
| **Return to USB Menu** | Close the game and return to the browser. No automatic save state is created. |

Both pads pass normal input to the game until the circle completes. The game may respond to those inputs. There are no direct Up + Fire shortcuts for SELECT or RESET.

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
| Pause menu does not open | Check that Couch Compliant is enabled and saved, the two-button pad is in Port 2 and `u26.stock` is absent. Release both buttons before retrying. |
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
