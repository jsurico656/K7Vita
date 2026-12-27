# K7Vita

An unofficial, fan-made port of the GameCube version of Killer7 to the PlayStation Vita. It is a static recompilation: the game's PowerPC code is translated to C on your own computer and runs natively on the Vita. It is not an emulator.

This repository contains no game data files. You need your own copies/ISOs of both US GameCube discs, and the prep EXE extracts all files from them and can send them to your vita in a few different ways, via FTP or USB.

Status:
1.0: complete and playable from start to finish. The game has been played through to the end credits on a real PS Vita (OLED, firmware 3.65).

The original game's target is 30 fps, and so is the port's. Dynamic resolution (for scenery only) is set up to slightly down-res busy moments in the game to keep the framerate as consistent as possible.


Features:
Native code with a GameCube graphics layer written for the Vita's GPU
Widescreen at the Vita's full 960 x 544, with 2D elements kept in proportion (movies stay 4:3)
Optional dynamic resolution that lowers only the scenery, never the characters
Ready-made shaders, to reduce stutter on first play
Invincibility toggle (this was never in any existing version of the game, and is exclusive to this Vita version). I think this game is a magnificent work of art, and needs to be experienced by anyone of any skill level. This allows anyone to finish the game and get to experience this. NOTE: Some sections require you to defeat an enemy without having it blow up on you, so if you find yourself unable to proceed in a section, it is due to the enemy exploding (which normally would've defeated your character) without you destroying it. If this happens, simply go out of the area and re-enter it, which will respawn the enemy and give you another chance

What you need:
A PS Vita or PS TV that can run homebrew (tested only on an OLED Vita)
libshacccg.suprx in ur0:/data/
CapUnlocker
DMR
About 2.2 GB of free space for the game files
Your own discs/ISO files, dumped as uncompressed .iso or .gcm


Installing
1. Download VPK

2. Copy the game files
Use Killer7 Vita Prep on Windows:

Pick your disc 1 and disc 2 images/ISOs. Every file is checked against known checksums.
Choose where the files go: over VitaShell's FTP, or to a memory card connected by USB.
Start the copy. If it is interrupted, run it again and it carries on.
The files end up in ux0:/data/k7vita/disc1 and ux0:/data/k7vita/disc2.

3. Install and play
Install the VPK with VitaShell and start it from the home screen.

Controls:
Vita	GameCube
Cross	A
Circle	B
Square	X
Triangle	Y
L / R	L / R
Select	Z
Start	Start
Left stick / right stick	Control stick / C-stick
Select + Cross turns invincibility on or off. The iris of the eye in the top left corner turns green while it is on.

Reporting a problem

Please include:

your Vita model and firmware
which version you use
where in the game it happens, and what you expected
a photo or screenshot
the logs in ux0:/data/k7vita/m4: boot.log, and boot-start.log and boot-mid.log if they are there (at most 1 MB each)
How it works
The game's executable is split into functions and translated to C.
Patches replace the slowest functions and fix problems specific to the port.
The GameCube's system library (graphics, audio, controller, disc, memory cards) is replaced with code written for the Vita.
Everything is compiled into a VPK. The game's data is read from your own files.

Credits
Killer7 was created by Grasshopper Manufacture and published by Capcom.
VitaSDK
vitaGL and vitaShaRK by Rinnegatamante
math-neon
taiHEN by yifanlu
decomp-toolkit by encounter
Port written with the help of Claude

Legal
This is a non-commercial fan project. It is not affiliated with, endorsed by or supported by Capcom, Grasshopper Manufacture, Nintendo or Sony. Killer7 and all related names and artwork belong to their owners.

The license in this repository covers only the code written for this project. It gives no rights to the game. Use only discs you own, and don't share game files or VPKs built from them.

License
