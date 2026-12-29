<p align="center"><img src="https://raw.githubusercontent.com/Kiwi-Laser/.github/main/profile/banner.png" alt="Kiwi Laser" width="820"></p>

<p align="center"><b>Kiwi Laser is made by a Kiwi who is laser focused on improving Linux Pandora's boxes.</b></p>

# Kiwilaser

Custom firmware for Linux-based **Pandora arcade boxes** (Rockchip RK3128). It starts from its own SD card or USB stick. Your original card stays as it is:
take the kiwilaser card out and put the original back, and the box is as before.

> **Pre-alpha.** For testers. Expect rough edges, and keep your original card safe.

💬 **Questions, feedback, test reports?** Join the community on **[Discord](https://discord.gg/cmaTfVmf9S)**.

## What you get

- **EmulationStation** as the start menu, with your games sorted by system. A game can also start by itself at switch-on.
- **RetroArch** with up to 128 emulators, and **MAME 2010** tuned for this box.
- Standalone emulators for NES, SNES, Mega Drive, Neo Geo and C64, plus OpenBOR.
- **The [Store](https://github.com/Kiwi-Laser/catalog)**, for a finished card, with the versions we consider stable:
  - ports such as OpenTyrian, Prince of Persia, OpenJazz, OpenClaw, DOSBox and Amiberry. Most need your own game files.
  - recomps: arcade games turned into programs of their own, built on your PC from your own ROMs. CPS-1, CPS-2, Killer Instinct 1 and 2.
  - newer versions of everything on the card.
- Versions for a **normal monitor** (VGA, HDMI) or a **CRT TV / 15 kHz arcade monitor**. The CRT versions are untested on a real CRT.

## How it works

1. Put your box's original SD card and an empty card or USB stick into a PC.
2. Run the **[Kiwilaser Installer](https://github.com/Kiwi-Laser/installer)** (Windows 10/11; for Linux in the terminal, from pre-alpha 2).
3. Answer a few questions. It copies your games and makes the new card.
4. Take the original card out of the box, put the kiwilaser card in, switch on.

Ports, recomps and new versions come later, whenever you like: put the card into your PC, start the installer and choose **Store** (from pre-alpha 2; it also works for cards that still
run Pandory). Building recomps on Windows needs WSL, Microsoft's Linux part of Windows. The installer sets it up; here is
[what Windows will ask you, and why](https://github.com/Kiwi-Laser/installer#what-windows-will-ask-you-and-why).

## Which boxes

All of these are Linux boxes with the RK3128 chip whose SD card has `had.zip` and `hadc.zip` (or `hads.zip`) in its `roms` folder.

| Box | Board / firmware date | State |
|---|---|---|
| Pandora Saga DX 5000 |  | **Works** (tested on a real box, with an earlier version) |
| Pandora Saga DX Plus (v1) |  | **Should work**, not tested on a real box yet |
| Pandora Saga DX Plus (v2) |  | **Should work**, not tested on a real box yet |
| Pandora Saga DX 2 Plus | RK3128 V1.1 | **Should work**, not tested on a real box yet |
| Pandora Saga DX 516 Vertical |  | **Should work**, not tested on a real box yet |
| Pandora Saga DX Special JAMMA |  | **Should work**, not tested on a real box yet |
| Pandora Box DX (v1, 32 GB), also called DX 1.1 | K6216, April 2020 | **Should work**, not tested on a real box yet. C64 emulator will not start: the box lacks a library |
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
If you have one of these boxes, please [tell us](https://github.com/Kiwi-Laser/installer/issues) how it went. Boxes without a board number are named as Pandory names them.

The same box can be sold with other firmware. The installer checks your card first: if it does not know the files, it writes nothing and shows a few
lines to send in an [issue](https://github.com/Kiwi-Laser/installer/issues), so the box can be added.

**Not supported**

- Android boxes, and there are no plans to add them: 3D Saga, Saga EX2, Pandora Games 3D, 3D WiFi, Treasure 3D, Key 7, Heroes 5, Box 9H, 28S
- Linux boxes with another system: Pandora 5S, 6S, 9, 9D, 11s Pro, 12, X Plus, 60S 3D, Saga 3333, Saga DX 3500, OS Austar L-01

## No games, no ROMs

Nothing here contains commercial games or the box maker's firmware. You use the files from your own card.
