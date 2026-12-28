<p align="center"><img src="https://raw.githubusercontent.com/Kiwi-Laser/.github/main/profile/banner.png" alt="Kiwi Laser" width="820"></p>

# Kiwilaser

Custom firmware for Linux-based **Pandora arcade boxes** (Rockchip RK3128). It starts from its own SD card or USB stick. Your original card stays as it is:
take the kiwilaser card out and put the original back, and the box is as before.

> **Pre-alpha.** For testers. Expect rough edges, and keep your original card safe.

## What you get

- **EmulationStation** as the start menu, with your games sorted by system. A game can also start by itself at switch-on.
- **RetroArch** with up to 128 emulators, and **MAME 2010** tuned for this box.
- Standalone emulators for NES, SNES, Mega Drive, Neo Geo and C64, plus OpenBOR.
- **Recomps**: arcade games turned into programs of their own, built on your PC from your own ROMs. CPS-1, CPS-2, Killer Instinct 1 and 2.
- Versions for a **normal monitor** (VGA, HDMI) or a **CRT TV / 15 kHz arcade monitor**. The CRT versions are untested on a real CRT.

## How it works

1. Put your box's original SD card and an empty card or USB stick into a PC.
2. Run the **[Kiwilaser Installer](https://github.com/Kiwi-Laser/installer)** (Windows 10/11).
3. Answer a few questions. It copies your games and makes the new card.
4. Take the original card out of the box, put the kiwilaser card in, switch on.

New recomps and updates come through the [catalogue](https://github.com/Kiwi-Laser/catalog): choose "Add or update recomps" in the installer.

## Which boxes

| Box | State |
|---|---|
| Pandora DX 5000 | an earlier build runs on the real box |
| Other DX-family boxes with known firmware (DX, DX mini, CX, King of Air 2 ...) | the installer recognises some of their firmware, **not tried on a real box** |
| Android-based boxes ("3D" models) and the Pandora 5S | not supported |

If the installer does not know your firmware, it stops before it writes anything and shows a few lines to send in an
[issue](https://github.com/Kiwi-Laser/installer/issues).

## No games, no ROMs

Nothing here contains commercial games or the box maker's firmware. You use the files from your own card.
