# Uzebox Project information:

Uzebox is an open Console based on the AVR 644 running at 28.6363MHz (8 times NTSC clock).
It generated NTSC signal based on AD725 chip, but there are hardware variants for other TV systems.
Please visit https://uzebox.org/ for more information.
The open source code of the project is hosted on https://github.com/uzebox/uzebox

# Uzebox Emulator — [Waveshare RP2350-PiZero](https://www.waveshare.com/rp2350-pizero.htm?srsltid=AY6E960KtD9qu06dZOb6tecDCL5vRD7r2Xvg3N7VHojP88CMgrjPvA9x)

User guide for the HDMI Uzebox player that runs on the Waveshare RP2350-PiZero board.

The picture is 640×480. Sound comes from the board’s audio output. Games are Uzebox `.uze` files. A set of games is already stored inside the board, and more can be added on a microSD card.

## What you need

- Waveshare RP2350-PiZero board
- HDMI cable and a display that accepts 640×480
- USB power, or the same USB cable used to install the firmware
- A USB keyboard, USB gamepad, USB mouse, or a keyboard with a built-in touchpad
- Optional: a microSD card for extra games and save data

Plug the USB device into the board’s USB host port before or after power-on. The board looks for a keyboard, a gamepad, and a mouse. Sound is not on that USB port. It comes from **GP11** on the 40-pin header, through the filter in [Wiring](#wiring).

## Install the UF2 file

The firmware is a single `.uf2` file. Installing it replaces the program currently on the board. It does not erase a microSD card.

1. Disconnect the board from USB.
2. Hold the **BOOT** button.
3. While holding BOOT, connect the board to the computer with a USB data cable.
4. Release BOOT. A new drive appears in the computer. Its name is usually `RP2350` or `RPI-RP2`.
5. Copy the `.uf2` file onto that drive. Do not put it in a subfolder.
6. The drive disappears by itself and the board restarts. That means the copy finished.

If no drive appears, try another USB cable (some cables are charge-only), another USB port, and repeat the BOOT step. You do not need special software to copy the file.

## First start

After power-on the board shows a logo on a black screen for about 4 seconds, then opens the game menu.

Connect HDMI before or just after power-on. If the display stays blank, check that it accepts 640×480 and that the cable is seated.

## The menu

The menu has two lists:

- **FLASH** — games stored inside the board. These work with no card inserted.
- **SD CARD** — games found in the `uzebox` folder on the microSD card.

The top of the screen shows which list is active. The active name is highlighted. Next to **SD CARD** you will see one of these:

| Badge | Meaning |
| --- | --- |
| `[NONE]` | No card is detected. |
| `[READING...]` | The card is being scanned. |
| `[INSERTED]` | The card is ready. |
| `[LOADING...]` | More names from a long SD list are being read. |

The left side is the game list. A `>` marks the selected game. `^` and `~` mean there are more games above or below the visible rows.

The right side is the **ROM INFO** box for the selected game: file name, author, year, size, and a short description when the game file contains one.

A status line under the title bar shows messages such as `READING SD CARD...`, `NO SD CARD`, `NO /UZEBOX FOLDER`, or `NO UZE FILES`.

### Move around and start a game

| Action | Keyboard | Gamepad | Mouse |
| --- | --- | --- | --- |
| Move the highlight | Up / Down | D-pad Up / Down | Roll the wheel |
| Jump a page | Page Up / Page Down | L / R shoulder | — |
| Jump to a title | Type the first letter | — | — |
| Switch FLASH / SD CARD | Left / Right, or Tab | D-pad Left / Right | Right button |
| Start the highlighted game | Enter | Start or A | Left button |
| Rescan the SD card | — | Select, while the SD list is open | — |

Typing a letter moves to the next title that starts with that letter, then wraps around the list.

On the SD list, **Select** by itself throws away the old index and reads the `uzebox` folder again. Use that after you add or delete games if the list does not update on its own.

The launch button is ignored until you release it, so the same press does not also start the game.

## Return to the menu

From a running game, use any one of these:

- **Esc** on the keyboard — returns immediately
- **Select + Start** held together for a short moment
- **Left and right mouse buttons** held together for about one second

If the game uses save data, the board writes it to the card when a card is present, then shows the menu again.

## USB devices

One USB device is supported at a time. These are recognized:

- USB keyboard
- USB gamepad (HID gamepad)
- USB mouse
- A keyboard with a built-in touchpad

The gamepad face buttons follow the Super Nintendo layout:

```text
        X
    Y       A
        B
```

X is the top button, A is the right button, B is the bottom button, and Y is the left button.

### Port 1: gamepad or mouse

Some games read a gamepad. Some read an SNES mouse.

- A mouse-only USB device is always the mouse.
- A keyboard-only or gamepad-only device is always the gamepad.
- With a keyboard that also has a touchpad, moving or clicking the pad switches Port 1 to the mouse. Pressing a gamepad button or a mapped key switches it back.
- **F1** toggles Port 1 between gamepad and mouse at any time, including in the menu.

### Keyboard — Player 1

| Uzebox control | Key |
| --- | --- |
| D-pad | Arrow keys |
| A | Space |
| B | Right Alt |
| X | N |
| Y | M |
| Start | Enter, or Enter on the numeric keypad |
| Select | Left Shift, Right Shift, or Tab |
| Left shoulder | Page Down |
| Right shoulder | Page Up |

### Keyboard — Player 2

| Uzebox control | Key |
| --- | --- |
| D-pad | W A S D |
| A | F |
| B | G |
| X | R |
| Y | T |
| Start | 1 |
| Select | 2 |
| Left shoulder | Q |
| Right shoulder | E |

Esc is not a game button. It always leaves the game and opens the menu.

## Wiring

This firmware does not read a Super Nintendo cable on the 40-pin header. Controllers, the keyboard, and the mouse all plug into the board’s USB host socket. That socket is already wired on the board. Picture and the microSD slot are on the board as well. The only cable you build is the audio filter.

### Pins this firmware uses

Leave these pins alone. They are already connected on the board, or they are the audio output.

| Function | GPIO | Where it is | What you do |
| --- | --- | --- | --- |
| USB host D+ | GP28 | USB host socket | Plug in the keyboard, gamepad, or mouse |
| USB host D− | GP29 | USB host socket | Same socket. D+ and D− are a pair |
| Audio | GP11 | 40-pin header, pin 23 | Build the filter below. Do not tie this pin straight to a speaker or to an amplifier input |
| HDMI picture | GP32, GP33, GP34, GP35, GP36, GP37, GP38, GP39 | Mini HDMI socket | Use an HDMI cable. Do not reuse these pins |
| microSD | GP30, GP31, GP40, GP43 | Card slot | Insert the card. Do not reuse these pins |

The computer USB port used to copy the UF2 file is a different socket from the USB host socket. Firmware install uses the computer port. Play uses the host port.

GP11 is a 0–3.3 V pulse stream. At silence it sits near 1.65 V. That is too strong and too harsh to feed an amplifier or a speaker by itself. The filter turns it into a normal line signal and removes the carrier. It cannot drive a speaker. Send the wiper of the volume pot to a line input or to a small amplifier module.

### Audio filter

Build this between GP11 and the amplifier:

```text
GP11 ── 1k ──┬── 3.3k ──┬── 10µF ──┬──► top of 10k audio-taper pot
             │          │    (+)    │
           10nF       3.3nF       100k
             │          │           │
            GND        GND         GND

pot: top = filter, bottom = GND, wiper = amplifier input
```

- The 1 kΩ and 10 nF are the first stage. The 3.3 kΩ and 3.3 nF are the second. Together they cut the carrier and leave the game audio.
- The 10 µF capacitor blocks the 1.65 V idle level. Its **positive** leg faces the board. The **negative** stripe faces the amplifier.
- The 100 kΩ resistor holds the amplifier side at 0 V and discharges the capacitor so plugging the cable in does not thump.
- The 10 kΩ pot is the volume control. Top lug to the filter, bottom lug to GND, wiper to the amplifier input.
- Use X7R or C0G ceramics for the 10 nF and 3.3 nF parts. Keep the ground wires short, back to a ground pin on the 40-pin header.

## microSD card

Use a normal FAT-formatted microSD card. On the card, create one folder:

```text
/uzebox
```

Put game files in that folder, not in the root of the card and not in a folder inside `uzebox`.

### Which files go there

- **Games:** files ending in `.uze`
- **Extra data:** files a game asks for, such as `.dat`, `.bin`, or `.uzv`, in the same `uzebox` folder
- **Saves:** the board creates `eeprom.bin` when a game writes its save data

Leave these two files alone. The board maintains them:

- `index.txt` — the sorted list used by the menu
- `eeprom.bin` — save data for games that use it

If you copy games from another computer, copy the `.uze` file and every extra file that game’s instructions name. A game that cannot find its extra file will start and then report a missing file, or show an empty picture.

The card can be inserted and removed while the menu is on screen. The badge changes to `[INSERTED]` or `[NONE]` after a short moment. Built-in FLASH games keep working with the card removed.

### Changing files while a game is running

You can take the card out during a game only when that game is no longer reading it.

- A game started from **FLASH** does not need the card, unless you want a save written to `eeprom.bin`.
- A game started from the **SD CARD** list is copied into the board before it runs. After that copy, the card can come out if the game does not open any other file.
- Leave the card in if the game loads pictures, tracks, levels, or a video from a separate file. Those reads fail if the card is gone.
- Files you add or delete while a game is running do not change that game. Return to the menu. The board notices the card and rebuilds the list. If the new game does not appear, open the SD list and press **Select**.

Do not remove the card while the screen says it is preparing or storing the game. Wait until the game picture is back.

## Games stored in the board

These appear under **FLASH**, in alphabetical order. No card is required.

| Title | File |
| --- | --- |
| Arkanoid | `ARKANOID.UZE` |
| Barbarian | `BARBARIN.UZE` |
| BitmapDemo | `bitmap-demo.uze` |
| Bugz | `bugz.uze` |
| Castlevania Vengeance (WIP) | `castlevania-wip.uze` |
| chess4uzebox | `Chess4uzebox.uze` |
| Controller Tester | `ControllerTester.uze` |
| DonkeyKong | `DonkeyKong.uze` |
| Flight of a Dragon (RC2) | `Foad.uze` |
| Frogger | `Frogger.uze` |
| H.E.R.O. | `hero.uze` |
| Kung-Fu Master | `KUNGFUM.UZE` |
| Lode Runner | `loderunner.uze` |
| Mode 13 Demo | `MODE13DM.UZE` |
| Mode 9 Demo | `MODE9DEM.UZE` |
| Moon Patrol (WIP) | `moon-patrol-wip.uze` |
| Music Demo + MIDI IN fix | `MusicDemo.uze` |
| Pac-Man | `PACMAN.UZE` |
| RLE Demo | `RLE_Demo.uze` |
| SpriteDemo | `SPRDEMO1.UZE` |
| SpriteDemo | `SPRDEMO2.UZE` |
| Square 232x200 Image Viewer | `SQImage.uze` |
| Square Kernel Sprites test | `SQSprtst.uze` |
| Starduino | `starduino.uze` |
| Stunt Car Racer | `stuntcar.uze` |
| Super Mario Demo | `SuperMarioDemo.uze` |
| Super Uze Brothers | `uzebros.uze` |
| Tetris | `TETRIS.UZE` |
| Uzesweeper | `uzesweeper.uze` |
| Vector Demo | `VectorDemo.uze` |
| Vector Game | `Vectgame.uze` |
| Video Mode 45 Demo | `VM45DEMO.UZE` |
| Video Mode 80 demo | `VM80DEMO.UZE` |

Some of these games ship with their pictures or level data already inside the board, so they find those files even with no card:

- **Square 232x200 Image Viewer** (`SQImage.uze`) includes `balaton.dat`, `bzmot190.dat`, `cheetaan.dat`, `forest.dat`, `icicles.dat`, `lizard.dat`, `lizpeek.dat`, `misty.dat`, `ngauge.dat`, `pheaseye.dat`, `plights.dat`, `riders.dat`, `rust.dat`, `shiriat.dat`, `soaring.dat`, `sokol.dat`, `sunset.dat`, `tunnel.dat`, and `wnight.dat`.
- **Square Kernel Sprites test** (`SQSprtst.uze`) includes `chwyvern.dat`.
- **Barbarian**, **Kung-Fu Master**, **Stunt Car Racer**, and **Super Uze Brothers** keep their extra data inside their own `.uze` file.

If the same file name also exists in the card’s `uzebox` folder, the card copy is the one the game sees.

**Bad Apple** is not stored in the board. Its video file is larger than the board’s memory. To play it, put both `BadApple.uze` and `BADAPPLE.UZV` in the card’s `uzebox` folder and start it from the SD list. The card has to stay inserted while the video plays.

Controller Tester is the built-in way to check that buttons, the mouse, and the keyboard mapping match the layout above.

## The “preparing ROM” screen

Sometimes the picture is replaced for a moment by:

```text
PREPARING ROM
IN FLASH CACHE
PLEASE WAIT...
```

The board is copying the game into its flash memory so the game has room to run, and so a later start of that same game can skip most of the work. The display stays up on purpose while that copy happens. It is not a crash.

You will see it in two situations:

- **Just before a larger game from the SD card starts.** Small games are kept in working memory and usually skip this screen. Larger ones are stored in flash first.
- **A short pause after a game has already started**, often before a new level or when a big game has been running for a while. The board is saving the prepared game into flash. The next time you launch that same game, this pause is shorter or does not appear.

Wait until the message goes away. Do not reset the board and do not pull the SD card during the message. A game that was already saved this way starts more quickly the next time, until a new firmware UF2 is installed.

## Uzebox features and compatibility

If you already know the original Uzebox console, here is how this emulator maps to it:

| Uzebox feature | Status in this firmware | Notes |
| --- | --- | --- |
| **Video modes** | Supported (all modes) | Runs standard Uzebox video modes (Mode 1, 2, 3, 9, 13, 45, 74, 80, etc.) and custom game kernels (Mode 17, Mode 19, Square Kernel, RLE, vector demos), displayed at 640×480p60 over HDMI. |
| **Color space** | RGB332 (256 colors) | Matches the original Uzebox 8-bit RGB332 color palette, including screen fade effects. |
| **Audio** | Supported (mono PWM) | Original Uzebox 8-bit sound output on **GP11** through the RC filter described in [Wiring](#wiring). |
| **SPI RAM** | 128 KB built-in | Supports games that use 64 KB or 128 KB SPI RAM (such as *Stunt Car Racer*, *Super Uze Brothers*, and *Square Kernel* demos). Games requiring larger expansion RAM (for example 4 MB) will not run. |
| **EEPROM** | 2 KB supported | Automatically loaded from and saved to `/uzebox/eeprom.bin` when a microSD card is inserted. |
| **SD card & Bootloader v5** | Supported | Works with standard FAT-formatted microSD cards (`/uzebox` folder), including games that read separate data files and self-loading Bootloader v5 `.uze` files with appended data. |
| **SNES / NES controllers (USB)** | Supported | Play via USB gamepad or USB keyboard (Player 1 and Player 2) plugged into the board’s USB host port. |
| **SNES Mouse** | Supported | Play via USB mouse or touchpad (auto-switches on combo keyboards, or toggle with **F1**). |
| **Uzebox Keyboard** | Supported | A USB keyboard also acts as the Uzebox keyboard for programs that use it. |
| **Original NES / SNES pad on GPIO** | Not enabled | Physical 40-pin header controller wiring is not active in this build; use the USB host port instead. |
| **MIDI port (DIN-5)** | Not enabled | External hardware MIDI input/output is not wired in this build. |
| **Uzenet (ESP8266 Wi-Fi)** | Not enabled | Networked Uzenet features require an external Wi-Fi module and are not active in this build. |

