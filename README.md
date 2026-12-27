# K7Vita

An unofficial, fan-made port of the GameCube version of Killer7 to the PlayStation Vita. It is a static recompilation: the game's PowerPC code is translated to C on your own computer and runs natively on the Vita. It is not an emulator.

> **This repository contains no game data files.** You need your own copies/ISOs of both US GameCube discs. The Killer7 Vita Prep EXE extracts all the files from them and can send them to your Vita over FTP or USB.


## Status

**1.0: complete and playable from start to finish.** The game has been played through to the end credits on a real PS Vita (OLED, firmware 3.65).

The original game's target is 30 fps, and so is the port's. Dynamic resolution (for scenery only) is set up to slightly down-res busy moments in the game to keep the framerate as consistent as possible.

## Features

- Native code with a GameCube graphics layer written for the Vita's GPU
- Widescreen at the Vita's full 960 x 544, with 2D elements kept in proportion (movies stay 4:3)
- Dynamic resolution that lowers only the scenery, never the characters
- Ready-made shaders, to reduce stutter on first play
- Invincibility toggle, exclusive to this Vita version

### About the invincibility toggle

This was never in any existing version of the game. I think this game is a magnificent work of art, and it needs to be experienced by anyone of any skill level. This allows anyone to finish the game and get to experience it.

> **Note:** Some sections require you to defeat an enemy without having it blow up on you. If you find yourself unable to proceed in a section, it is because the enemy exploded (which normally would have defeated your character) without you destroying it. If this happens, simply leave the area and re-enter it. This respawns the enemy and gives you another chance.

## What you need

- A PS Vita or PS TV that can run homebrew (tested only on an OLED Vita)
- `libshacccg.suprx` in `ur0:/data/`
- CapUnlocker plugin
- DMR plugin
- About 2.2 GB of free space for the game files
- Your own discs/ISO files, dumped as uncompressed `.iso` or `.gcm`:

| Disc | Game ID | Region |
|---|---|---|
| Disc 1 | GK7E08, disc 1 | US |
| Disc 2 | GK7E08, disc 2 | US |

European and Japanese versions are not supported. Neither are compressed or trimmed images (RVZ, NKit).

## Installing

### 1. Download the VPK

### 2. Copy the game files

Use **Killer7 Vita Prep** on Windows:

1. Pick your disc 1 and disc 2 images/ISOs. Every file is checked against known checksums.
2. Choose where the files go: over VitaShell's FTP, or to a memory card connected by USB.
3. Start the copy. If it is interrupted, run it again and it carries on.

The files end up in `ux0:/data/k7vita/disc1` and `ux0:/data/k7vita/disc2`.


(Alternative) Use Dolphin to prep the game files:

Dolphin works for this. The one catch is that Dolphin names a folder files where the game expects root, so it has to be renamed. The full guide is in DOLPHIN.md, ready to put on GitHub next to the README. Here are the steps:

1. Extract both discs

Make a folder called k7vita with two empty folders inside: disc1 and disc2.
Add your disc images to Dolphin's game list.
Right-click disc 1 and choose Properties, then open the Filesystem tab.
Right-click the top entry, Disc, and choose Extract Entire Disc... Pick your disc1 folder.
Do the same for disc 2 with your disc2 folder. Never put both discs in the same folder.

2. Rename the folders

In both disc1 and disc2, rename files to root. Leave sys as it is.
Count the files in each root folder, including subfolders. Disc 1 should have 3,507 and disc 2 should have 2,817.

3. Copy to the Vita

In VitaShell, press START and set the SELECT button to USB or FTP. Go back and press SELECT.
Copy the whole k7vita folder into ux0:/data/.
If ux0:/data/k7vita already exists, merge the folders and don't delete the old one, because your saves are in there.

You should end up with ux0:/data/k7vita/disc1/root, disc1/sys, disc2/root and disc2/sys.

4. Play

Make sure libshacccg.suprx is in ur0:/data/ and the plugins from the README are installed.
Install the Killer7 VPK with VitaShell and start the game.

### 3. Install and play

Install the VPK with VitaShell and start it from the home screen.

## Controls

| Vita | GameCube |
|---|---|
| Cross | A |
| Circle | B |
| Square | X |
| Triangle | Y |
| L / R | L / R |
| Select | Z |
| Start | Start |
| Left stick / right stick | Control stick / C-stick |

**Select + Cross** turns invincibility on or off. The iris of the eye in the top left corner turns green while it is on.

## Reporting a problem

Please include:

- your Vita model and firmware
- which version you use
- where in the game it happens, and what you expected
- a photo or screenshot
- the logs in `ux0:/data/k7vita/m4`: `boot.log`, and `boot-start.log` and `boot-mid.log` if they are there (at most 1 MB each)

## How it works

1. The game's executable is split into functions and translated to C.
2. Patches replace the slowest functions and fix problems specific to the port.
3. The GameCube's system library (graphics, audio, controller, disc, memory cards) is replaced with code written for the Vita.
4. Everything is compiled into a VPK. The game's data is read from your own files.

## Credits

- Killer7 was created by Grasshopper Manufacture and published by Capcom.
- [VitaSDK](https://vitasdk.org)
- [vitaGL](https://github.com/Rinnegatamante/vitaGL) and [vitaShaRK](https://github.com/Rinnegatamante/vitaShaRK) by Rinnegatamante
- [math-neon](https://github.com/Rinnegatamante/math-neon)
- [taiHEN](https://github.com/yifanlu/taiHEN) by yifanlu
- [decomp-toolkit](https://github.com/encounter/decomp-toolkit) by encounter
- Port written with the help of Claude

## Legal

This is a non-commercial fan project. It is not affiliated with, endorsed by or supported by Capcom, Grasshopper Manufacture, Nintendo or Sony. Killer7 and all related names and artwork belong to their owners.

The license in this repository covers only the code written for this project. It gives no rights to the game. Use only discs you own, and don't share game files or VPKs built from them.

## License
Full source code is licensed under GNU GPL v3.0 (LICENSE).
