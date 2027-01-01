# Kiwilaser – Custom Firmware for Pandora Box Arcade Systems

**English** · [Español](https://github.com/Kiwi-Laser/.github/blob/main/profile/README.es.md) · [中文](https://github.com/Kiwi-Laser/.github/blob/main/profile/README.zh-CN.md) · [Русский](https://github.com/Kiwi-Laser/.github/blob/main/profile/README.ru.md)

<p align="center"><b>Kiwi Laser is made by a Kiwi who is laser focused on improving Linux Pandora's boxes.</b></p>
<p align="center"><a href="https://github.com/Kiwi-Laser/installer/blob/main/WALKTHROUGH.md"><b>&#9654; Start here: step-by-step walkthrough with pictures (Windows)</b></a></p>


**Kiwilaser is an open-source custom firmware (CFW) for Linux-based Pandora Box arcade machines using the Rockchip RK3128 processor.**

It starts from its own SD card or USB stick, in place of your original card, and brings EmulationStation, RetroArch, arcade emulation and more.
Looking for a Pandora Box **jailbreak**? This does that job, and nothing on your original card is changed: put it back in, and the box is as before.

Compatible with selected Pandora Saga DX, Pandora Box DX and Pandora Box CX systems. [See the full list](#supported-pandoras-box-models).

**[Walkthrough](https://github.com/Kiwi-Laser/installer/blob/main/WALKTHROUGH.md)** · **[Preview videos (scraping)](https://github.com/Kiwi-Laser/installer/blob/main/SCRAPING.md)** · **[Copy games over the network](https://github.com/Kiwi-Laser/installer/blob/main/NETWORK-FOLDER.md)** · **[Download](https://github.com/Kiwi-Laser/installer/releases)** · **[Is my box supported?](#supported-pandoras-box-models)** · **[Ports and emulators](https://github.com/Kiwi-Laser/catalog)** · **[Speed](#measured-speed-on-a-real-box)** · **[Add games](#how-to-add-games-to-a-pandora-box)** · **[Controls](#controls-no-select-button-or-keyboard-needed)** · **[Xbox controller](#xbox-controller)** · **[Help test](#testers-wanted)** · **[FAQ](#faq)** · **[Discord](https://discord.gg/cmaTfVmf9S)**

[![The Kiwilaser Installer on Windows: the first page](https://raw.githubusercontent.com/Kiwi-Laser/installer/main/screenshots/windows-installer-welcome.png)](https://github.com/Kiwi-Laser/installer/blob/main/WALKTHROUGH.md)


> **Looking for Pandora Box CFW testers!** Kiwilaser is now in **alpha** and needs owners of compatible Pandora arcade machines to help test hardware compatibility and
> [report bugs](https://github.com/Kiwi-Laser/installer/issues). Expect rough edges, and keep your original card safe.

💬 **Questions, feedback, test reports?** Join the community on **[Discord](https://discord.gg/cmaTfVmf9S)**.

## What the custom firmware adds

- **EmulationStation** as the start menu, with your games sorted by system. Search, favorites, last played, video previews, and a game can start by itself at switch-on.
- **RetroArch 1.22.2** with up to 128 emulators, save states and rewind, and **MAME 2010** tuned for this box.
- Standalone emulators for NES, SNES, Mega Drive, Neo Geo and C64, plus OpenBOR.
- **The [Store](https://github.com/Kiwi-Laser/catalog)**, for a finished card, with the versions we consider stable:
  - ports such as OpenTyrian, Prince of Persia, OpenJazz, OpenClaw, DOSBox and Amiberry. Most need your own game files.
  - a **Dreamcast** emulator, Reicast, for your own games. [Measured speed](#dreamcast-speed-reicast-emulator).
  - recomps: arcade games turned into programs of their own, built on your PC from your own ROMs. **Killer Instinct at 60 fps without frameskip**, Killer Instinct 2, and up to 96 CPS-1 and CPS-2 games.
  - newer versions of everything on the card.
- Versions for a **normal monitor** (VGA, HDMI) or a **CRT TV / 15 kHz arcade monitor**. The CRT versions are untested on a real CRT.
- **More than 80 systems**, from arcade, NES, SNES, Mega Drive and PlayStation to Amiga, C64, DOS and MSX. Choose the emulator for each game.
- **TATE mode** for turned screens, and sound through a USB audio adapter.

## Measured speed on a real box

Measured on a Pandora Saga DX 5000 at 640x480. Its screen refreshes 59.5 times a second, so 59 to 60 fps is full speed for most games. The other supported boxes have the same RK3128 chip, but nobody has measured them yet.

| Game | How it runs | Measured |
|---|---|---|
| Killer Instinct 1 and 2 | recomp | **59.5 fps on all 24 stages**, frameskip off. The first 15 seconds after the start are slower |
| 16 Capcom games, among them Alien vs. Predator, Cadillacs and Dinosaurs, Final Fight, Street Fighter II, The Punisher and X-Men: Children of the Atom | recomp | **59.6 fps**, every picture drawn |
| Super Smash Bros. (Nintendo 64) | port | **59.4 to 59.7 fps** on all nine stages, with four fighters |
| Mario Kart 64 | port | **29.8 fps** with one and with two players, no picture left out. That is full speed: one picture for every second refresh |
| Marvel vs. Capcom 2 | port | **59.3 fps** on average (arcade version), **59.5 fps** (Dreamcast version) |
| Street Fighter III: New Generation | port | **full speed**, with a short hitch at some scene changes |
| NBA Jam | port and recomp | **54.7 fps**, 0 of 6,600 pictures left out, with one player. That is full speed: the arcade board itself runs at 54.7 |
| Metal Slug 1, 2 and 5, The King of Fighters '98, Windjammers | Geolith, the accurate Neo Geo emulator | **59.2 fps**, no picture left out |
| Turrican, The Chaos Engine, Lemmings | Amiberry (Amiga) | **full speed** in play |

**MAME 2010** draws its picture on a second processor core. Its raw speed, where 100 % is full speed: Street Fighter II 381 %, The Simpsons 325 %, Metal Slug 184 %, Mortal Kombat II 168 %, NBA Jam 149 %.

**Not at full speed:** Golden Axe: The Revenge of Death Adder in MAME 2010 (about 90 %). MAME 2010 knows about 8,800 sets and only a small part was tried; 3D games may be slow, and a game that does not run in MAME 0.139 does not run here.

### Dreamcast speed (Reicast emulator)

Dreamcast games run in Reicast, from the [Store](https://github.com/Kiwi-Laser/catalog). It needs your own games and your own BIOS files. Measured on the same Pandora Saga DX 5000 at 640x480, on 30 December 2026:

| Game | Speed (100 % = as on the console) | Pictures shown per second |
|---|---|---|
| Marvel vs. Capcom 2 | **99 to 100 %** | 59 to 60 in a fight |
| Space Channel 5 | **99 to 100 %** in the first level, short dips to 94 % | 28 to 30, the game makes 30 |
| Soulcalibur | **99 to 100 %** | 48 to 55 of 60 in a fight, mostly 48 |
| Jet Set Radio | **99 to 100 %** | 29 to 30 in play, all that the game makes |
| Crazy Taxi 2 | **99 to 100 %** | 41 to 60 while driving, mostly about 51 |
| Sonic Adventure 2 | **98 to 100 %** | 36 to 40 of 60 in the first level |
| Shenmue (disc 1) | **97 to 100 %** in the house, 83 to 92 % in the heaviest scenes of the opening | 24 to 30 in the house |
| Unreal Tournament | **95 to 100 %** in most of a match, 80 to 90 % in the heaviest places | 34 to 60 |

Marvel vs. Capcom 2, Space Channel 5 and Unreal Tournament were measured with version [pandorydx-20261230-2](https://github.com/Poligraf/reicast-emulator/releases/tag/pandorydx-20261230-2), the other games with the version before it. That newer version made Space Channel 5 faster (84 to 92 % before) and Unreal Tournament too (52 to 76 % in open places before).

At 100 % the game and its sound run at the right speed. Two things keep it there by themselves when a game is heavy: the emulator leaves out some pictures, never two in a row, and it lets the console's processor do less, never below 70 % (KEEP FULL SPEED in its menu). The streets in Shenmue are not measured yet. These are short runs with less than a minute of play each. Other games are not measured yet, and some will be slower.

## How to install custom firmware on a Pandora's Box

1. Put your box's original SD card and an empty card or USB stick into a PC.
2. [Download the **Kiwilaser Installer**](https://github.com/Kiwi-Laser/installer/releases) for Windows 10/11 or Linux and run it.
3. Answer a few questions. It copies your games and makes the new card.
4. Take the original card out of the box, put the kiwilaser card in, switch on.

Ports, recomps and new versions come later, whenever you like: put the card into your PC, start the installer and choose **Store** (it also works for cards that still
run Pandory). Building recomps on Windows needs WSL, Microsoft's Linux part of Windows. The installer sets it up; here is
[what Windows will ask you, and why](https://github.com/Kiwi-Laser/installer#what-windows-will-ask-you-and-why).

## How to add games to a Pandora Box

The installer copies the games from your original card. To add your own, put the kiwilaser card into your PC, copy the files into the right folder and start the box again. Make the folder if it is not there.

You can also leave the card in the box and [copy games from your Windows PC over the network](https://github.com/Kiwi-Laser/installer/blob/main/NETWORK-FOLDER.md).

| Games | Folder on the card |
|---|---|
| Arcade (MAME, FinalBurn) | `roms` or `roms_kiwilaser/arcade` |
| Arcade, MAME 2010 (0.139) sets | `mame2010` |
| NES / Famicom | `roms_fc` |
| Super Nintendo (SNES) | `roms_sfc` |
| Mega Drive / Genesis | `roms_md` |
| PlayStation (PS1) | `roms_kiwilaser/psx` |
| Game Boy, Game Boy Color, Game Boy Advance | `roms_kiwilaser/gb`, `gbc`, `gba` |
| Master System, Game Gear | `roms_kiwilaser/mastersystem`, `gamegear` |
| PC Engine / TurboGrafx-16 | `roms_kiwilaser/pce` |
| Neo Geo | `roms_kiwilaser/neogeo` |
| Commodore 64, Amiga | `roms_kiwilaser/c64`, `amiga` |

Some systems also need a BIOS file, for example PlayStation, Amiga and Neo Geo. BIOS files go into `roms_kiwilaser/bios`; keep `neogeo.zip` next to your Neo Geo games as well.

The full list, with file types and emulators, is in `kiwilaser/es/README.txt` on the card and under **Start > HELP** on the box.

## Controls: no Select button or keyboard needed

In a RetroArch game, **hold Start**, then press:

| Button | What it does |
|---|---|
| Start of player 2 | open or close the RetroArch menu |
| 1 | quick save |
| 2 | quick load |
| 3 | rewind, as long as you hold it |
| 4 | quit the game |
| 5 / 6 | previous / next save slot |

In arcade games Start also puts in the coin. In MAME 2010 both Start buttons together open MAME's own menu.

**In the start menu:** choose a game, press button 1 and hold Start until **GAME OPTIONS** opens. There you choose the emulator for this game or for the whole system, turn the picture (TATE), add a favorite, or let the game start at switch-on.

<a id="xbox-controller"></a>
### Xbox controller on a USB cable

An Xbox controller works without any setup. You do not need the joystick and buttons of the cabinet. **Choose the game with the controller:** then it is player 1, and a second controller is player 2.

| Xbox controller | In a game | In the start menu |
|---|---|---|
| D-pad or left stick | joystick | move |
| A | button 1 | choose |
| B | button 2 | back |
| X | button 3 | |
| Y | button 4 | |
| LB | button 5 | one page up |
| RB | button 6 | one page down |
| Start | Start, and the coin in arcade games | open the main menu |
| Back (View) | Select | |
| **Xbox button** | **open or close the menu** of RetroArch or MAME 2010 | |
| **Back + Start together** | **quit the game** | |

In a RetroArch game you can also **hold Start** and press A (quick save), B (quick load), X (rewind), LB or RB (save slot).

- **Needs EmulationStation v82 or newer.** To update: put the card into your PC, open the installer, choose **Store** and install **EmulationStation, the menu**.
- Xbox 360, Xbox One, Xbox Series and other XInput controllers, such as many from 8BitDo, on a USB cable. Bluetooth and the wireless adapter of Xbox One and Series do not work.
- If you choose the game with the buttons of the cabinet, controllers are players 3 and 4 in games that have them.
- Some ports have their own menu and do not react to the Xbox button.

Tested on a Pandora Saga DX 5000 with an Xbox 360 controller. Other controllers, and the Xbox button in MAME 2010, are not tested yet.

## Testers wanted

Kiwilaser is in **alpha**. One box is confirmed so far, the Pandora Saga DX 5000. Every other model in the table below needs its first tester, and that can be you.

**Most wanted:** any Pandora Box DX, CX or EX, the other Saga DX models, JAMMA boards, a CRT TV or 15 kHz arcade monitor, and anyone who can build recomps on Windows.

1. Make a card with the [installer](https://github.com/Kiwi-Laser/installer/releases). Your original card is only read.
2. Start the box with it. Try the menu, the buttons, the sound and a few games.
3. In the menu press **Start**, choose **SAVE LOG FOR SUPPORT** and wait 10 seconds. Switch off and put the card into your PC.
4. Post your box's name, what worked, what did not, and the file `kiwilaser/es/kiwilaser-report.txt` in an [issue](https://github.com/Kiwi-Laser/installer/issues) or on [Discord](https://discord.gg/cmaTfVmf9S).

The report holds the names of the last games you played and no passwords. Issues are public. "It just works" is a useful report too: it moves your box from "should work" to "works".

## Supported Pandora's Box models

Shops sell these boxes under many names, often with a game count such as "2800 in 1", "3000 in 1" or "5000 in 1". The name and the count do not tell you for sure what is inside.
**To check yours:** put its SD card into a PC and look in the `roms` folder. `had.zip` together with `hadc.zip` or `hads.zip` means it is the right kind of box.

All of these are Linux boxes with the RK3128 chip whose SD card has `had.zip` and `hadc.zip` (or `hads.zip`) in its `roms` folder.

| Box | Board / firmware date | State |
|---|---|---|
| Pandora Saga DX 5000 |  | **Works** (tested on a real box) |
| Pandora Saga DX Plus (v1) |  | **Should work**, not tested on a real box yet |
| Pandora Saga DX Plus (v2) |  | **Should work**, not tested on a real box yet |
| Pandora Saga DX 2 Plus | RK3128 V1.1 | **Should work**, not tested on a real box yet |
| Pandora Saga DX 516 Vertical |  | **Should work**, not tested on a real box yet |
| Pandora Saga DX Special JAMMA |  | **Should work**, not tested on a real box yet |
| Pandora Box DX (v1, 32 GB), also called DX 1.1 | K6216, April 2020 | **Should work**, not tested on a real box yet. C64 emulator: needs its version of 2026-12-30 or newer, which the Store has |
| Pandora Box DX 1.1 JAMMA |  | **Should work**, not tested on a real box yet |
| Pandora Box DX 1.2 |  | **Should work**, not tested on a real box yet |
| Pandora Box DX 1.3 (32 GB) | K6389, January 2021 | **Should work**, not tested on a real box yet |
| Pandora Box DX 1.3 / King of Air 2 (32 GB) | K6392, January 2021 | **Should work**, not tested on a real box yet |
| Pandora Box DX 1.3 Console Edition ("mini", 32 GB) | April 2021 | **Should work**, not tested on a real box yet |
| Pandora Box DX 1.4 JAMMA (v1, 32 GB) | K6392, July 2021 | **Should work**, not tested on a real box yet |
| Pandora Box DX 1.4 JAMMA (v2) |  | **Should work**, not tested on a real box yet |
| Pandora Box DX 1.4 JAMMA (v3) |  | **Should work**, not tested on a real box yet |
| Pandora Box DX 1.4 (v1) |  | **Should work**, not tested on a real box yet |
| Pandora Box DX 1.4 (v2) |  | **Should work**, not tested on a real box yet |
| Pandora Box EX |  | **Should work**, not tested on a real box yet |
| Pandora Box CX 2800 | K6327, July 2020 | **Should work**, not tested on a real box yet |
| Pandora Box CX 1.2 |  | **Should work**, not tested on a real box yet |

"Should work" means: the installer recognises the files on that box's card and can make a kiwilaser card from them. This was only checked on a PC. Your original card is not changed, so you can always go back.
If you have one of these boxes, please [tell us](https://github.com/Kiwi-Laser/installer/issues) how it went.

The same box can be sold with other firmware. The installer checks your card first: if it does not know the files, it writes nothing and shows a few
lines to send in an [issue](https://github.com/Kiwi-Laser/installer/issues), so the box can be added.

**Not supported**

- Android Pandora boxes, and there are no plans to add them: 3D Saga, Saga EX2, Pandora Games 3D, 3D WiFi, Treasure 3D, Key 7, Heroes 5, Box 9H, 28S
- Linux Pandora boxes with another system: Pandora 5S, 6S, 9, 9D, 11s Pro, 12, X Plus, 60S 3D, Saga 3333, Saga DX 3500, OS Austar L-01

## What is inside a Pandora Box DX or Saga DX

Read from a Pandora Saga DX 5000. All supported boxes use the same chip.

| | |
|---|---|
| Chip | Rockchip RK3128: four ARM Cortex-A7 cores (32-bit, with NEON) |
| Graphics | ARM Mali-400, OpenGL ES 2.0. It normally runs at 200 MHz; our newer 3D ports raise it to 480 MHz while you play |
| Memory | 256 MB, about 165 MB of it free when a game starts |
| System | Linux 4.4, glibc 2.26, SDL 2.0.7 |
| Picture | 640x480 is what we test on the box. 1280x720 was mostly checked on a PC only |

## FAQ

### Is this a Pandora's Box jailbreak?

It does what most people mean by that: it lets the box run other software, such as RetroArch, EmulationStation and ports. The usual name is custom firmware, or CFW. Nothing on your original card is changed, because Kiwilaser starts from its own SD card or USB stick.

### Can RetroArch or EmulationStation run on a Pandora Box DX?

Yes, if your box is one of the [supported models](#supported-pandoras-box-models). A kiwilaser card has both: EmulationStation is the start menu, and RetroArch comes with up to 128 emulators.

### Will it change or brick my Pandora's Box?

The installer only reads your original SD card, and Kiwilaser runs from a separate card or USB stick. To go back, put the original card in again. It is still alpha, so keep that card safe.

### Can a Pandora Box run Killer Instinct at full speed?

Yes. With the Killer Instinct recomp from the Store it runs at 60 fps without frameskip: we measured 59.5 fps, the refresh rate of the screen, on all 24 stages of the two games. You need your own `kinst.zip` and `kinst.chd`, and the installer builds the game on your PC.

### Is my Pandora Box Linux or Android?

Look at its SD card on a PC. If the `roms` folder has `had.zip` with `hadc.zip` or `hads.zip`, it is a Linux box of the kind Kiwilaser is made for. Android boxes, such as the 3D Saga, Saga EX2 and Box 9H, are not supported.

### My Pandora Box SD card is broken. Can Kiwilaser replace it?

Not without the original files. The installer needs the firmware files from your own card and does not include them. A copy of the card's files in a folder on your PC works too, so make that copy while the card still works.

### Does the card or stick have to be FAT32, and can it be USB?

Yes to both. The installer can format the card or stick for you, also above 32 GB. That erases it. When you start from USB, take the original SD card out first: the box reads the SD slot before USB.

### Does it work on a CRT or in a JAMMA arcade cabinet?

There are versions for CRT TVs and 15 kHz arcade monitors, but nobody has tested them on a real CRT yet. Use such a card only on a CRT, never on a computer monitor, and switch off at once if the picture rolls or stays black. Several JAMMA boards are in the table above as "should work". Testers are very welcome.

### Does this work on a card that already runs Pandory?

Yes, on a supported box. If Pandory already patched your card, the installer does not use the patched files. It takes your box's original files from the backup on that card. The Store can also update cards that still run Pandory.

### The screen stays black at the first start. Is it broken?

Give it about a minute. At the first start of a card with many games the menu reads all of them. Later starts take seconds.

### MAME shows a text and does not go on. What now?

That is MAME's legal notice, shown the first time each game is started. Move the stick left, then right.

### Can a game start by itself at switch-on?

Yes. Set **START AT BOOT** to on in the GAME OPTIONS of that game. When you quit it, the menu opens. To skip the game once, hold Start while you switch on.

### Does it have RetroAchievements?

They are built into RetroArch and switched off. You turn them on in RetroArch under Settings > Achievements. The box needs a network connection for them.

### Are games or ROMs included?

No commercial games are. You use the games from your own card and your own files.

## No games, no ROMs

Nothing here contains commercial games or the box maker's firmware. You use the files from your own card. Kiwilaser is a community project, not made or supported by the makers or sellers of these boxes.

## Credits

The start-up hook in the box's firmware files is based on Team Pandory's `dxrepack`, with our own changes. Cards made before 2027 also use a launcher based on their `dxnative`. Thank you!

## License

Kiwilaser's own code is licensed under the [GNU General Public License v3.0](https://github.com/Kiwi-Laser/installer/blob/main/LICENSE) (GPL-3.0). The emulators, ports and other third-party software keep their own licenses.
