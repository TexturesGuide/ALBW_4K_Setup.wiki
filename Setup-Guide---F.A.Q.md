# [Video Preview](https://www.youtube.com/watch?v=qPccNwzhfV8)

# Installation:

## For Windows users:
There is minimal installation required! Simply extract the folder on your desktop (or if that's not possible, preferably on your fastest hard drive), and start the emulator using "Zelda ALBW 4K.exe" then get [your own dumped game rom](https://3ds.hacks.guide/dumping-titles-and-game-cartridges.html) of Zelda: A Link Between Worlds and load it.
**NO GAME ROM OR GAME FILES ARE INCLUDED WITH THIS TEXTURE PACK. DO NOT ASK FOR THEM HERE OR ON DISCORD, OR YOU WILL BE MUTED.**

 

## If you're on Mac or Linux:
Manually download a 3ds emulator for your operating system and copy all the folders and files inside from the texture pack's "user" folder over to your default emulator directory. On macOS and most distributions of Linux, that would be inside of ~/.local/share/citra-emu/. Then make sure to enable "Load Custom Textures" in the emulator Graphics Settings > Advanced tab, or else the custom textures won't load!

​

## For SteamDeck users:

For SteamDeck users the installation is slightly different, and there are two alternate ways to do it (one is a fair bit simpler than the other):
​

## Method #1- Using RetroDeck:
[Follow the instructions here](https://retrodeck.readthedocs.io/en/latest/) on how to install texture packs into RetroDeck (faster and simpler than installing manually)

 
## Method #2- The manual method:
Go into desktop mode. First install a 3ds emulator [using something like Flatpak](https://flathub.org/apps/details/org.citra_emu.citra). If you installed the emulator using Flatpak or Emudeck, your emulator directory will be located inside of ~/.var/app/org.citra_emu.citra/data/citra-emu - You must first [right click inside the emulator directory > Menu > Check the box for "Show Hidden Files"](https://i.imgur.com/NsIv3yl.jpg) or else you may not be able to access the emulator folder. This will make it possible to navigate to the necessary emulator folder. The rest of the installation is the same as for Linux/MacOS, which you can find above.

​

## For Android users:
The process is very similar to that of Mac and Linux. First download the latest version of a 3ds emulator, install it on your device and try running your game rom in it to make sure everything is working before installing the texture pack itself. Next, download the 1080p version of the texture pack on your device (the 4K version might not work on some android devices) and extract it using any .zip unarchival app (some android versions have this feature built in, whilst some require a third party app to unzip .zip files). Once that is done, open the texture pack folder and navigate to the user > load > textures folder.

Next, copy the folder called "00040000000EC300" to this location on your device; Internal Storage/citra-emu/load/textures

**IMPORTANT: If you are playing the European (PAL) version of the game, you _MUST_ rename the folder from 00040000000EC300 to 00040000000EC400 or else the custom textures won't display!**

Now finally, enable the "Load Custom Textures" option inside the emulator Graphics Settings. Then set the "Internal Resolution" in the Graphics Settings to a higher value than the default 1x (start with 2x and increase from there, if it starts to lag lower the internal resolution again). Then start the game. It should say "4K" on the title screen, that's how you know it's working. Enjoy!


If you encounter any issues with the texture pack please post them on [Discord](https://discord.gg/zk9Ypke)!
 

Enjoy!

​

## How do I get the game rom?

No game files are distributed with this texture pack, since that would be illegal. You need to get the game rom yourself. The legal way is to dump the game yourself from your own 3DS or 2DS console. [Information on how to dump your own game rom legally can be found here.](https://3ds.hacks.guide/dumping-titles-and-game-cartridges.html)



# F.A.Q (Frequently Asked Questions):

## The game crashes on startup! ("A fatal error occured" or something similar to that)

This can occur for various reasons:

* Generally, this error is most often caused by the save data folder being located too far into other folders, causing the character limit in Windows to get exceeded when the game is trying to load or save data. Try moving the whole texture pack folder to your desktop or some other folder close to the root of the drive and see if that fixes the issue!

* If that doesn't fix the problem, try uninstalling any other mods you may have installed.

* Check if “Preload Custom Textures” is enabled. If it is, try disabling it.

* If you’re using an NVIDIA Graphics Card, try updating your Graphics Card drivers through NVIDIA GeForce Experience.

* Try lowering the internal resolution in the Graphics Settings in the emulator.

* Try disabling “Load Custom Textures” in the Graphics Settings. If this solves your problem, please get in contact with me either through [Patreon Private Messages](https://www.patreon.com/henrikomagnifico) or on [Discord](https://discord.gg/henriko-magnifico-official-discord-246959068298608640).

* If nothing else works, please get in contact with me (see above!)

​

## Some textures are looking really weird / being replaced with other textures!

This is a known issue and is likely the result of a bug in emulator where custom textures don't load in at the correct locations if the amount of free memory is running low. The fix is surprisingly simple, just disable "Linear Filtering" inside of the Graphics Settings and restart the game. Keep in mind that you should refrain from loading save states frequently, since it's prone to make the bug appear more frequently. You should only save and load the game through the in-game save system, if possible.

​

## Why is the game crashing / freezing on startup or after a while?

The most likely reason is because you have "Preload Custom Textures" enabled in the Graphics Settings. This feature is known to be unstable at times and can cause issues like freezing and crashes. Try disabling this feature if it's enabled and see if this fixes the problem.

​​

​

## My game is crashing at seemingly random instances / when entering a new scene or area!

This is usually caused by your graphics card not supporting OpenGL 3.3, possibly due to outdated graphics drivers, or a corrupt disk shader cache. It can be fixed by simply opening up the Graphics settings, go to the "Advanced" tab and uncheck "Use Disk Shader Cache". Next, go to the "Enhancements" tab in the Graphics settings and set the active Post-Processing Shader to "none (builtin)".

​

## Changelog:

1.1.0 (2021-12-16):

Made several vast improvements to Lorule, with many new environment textures.

Upgraded dungeon textures all across the first two dungeons (Eastern Palace and the House of Gales)

Added a region switching script to make switching between PAL/NTSC/JAP super simple!

New 4K item menu textures

New completely remade eye-textures for Link and several NPCs

Overall upgraded UI

Fixed several bugs and other issues (save states from 1.0.0a are NOT compatible with 1.1.0 or beyond!)

​

1.0.0a (2021-10-02):

 Fixed several minor issues, including the texture pack not loading on the European (PAL) version of the game.

​

1.0.0 (2021-10-01):

 Initial release.