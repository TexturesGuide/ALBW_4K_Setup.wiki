# Installation:

### If you're on Windows, Mac or Linux:
1. Manually download a 3ds emulator for your operating system. For various reasons I'm not going to tell you which one is the best or where to get one, but a simple search will grant you plenty of results. Once that's done, run the emulator and add your game rom directory to it so that the game appears in the games list.

2. Next, **copy ALL the files** from the **00040000000EC300** folder in the texture pack directory inside the _**user > load > textures**_ folder, into the **_custom textures directory_** for the game for your own region version, which you can access by opening up the emulator and right clicking on the game in the games list > "**Open Custom Textures Location**". This folder's name varies by region, and the numbers at the end define your region version.

You can tell which version you're using by the folder name of your custom textures directory;

**USA/NTSC Version = 00040000000EC300**

**Japanese Version = 00040000000EC200**

**PAL/European version = 00040000000EC400**

3. Once the files have been copied over, make sure to enable "**Load Custom Textures**" in the **Graphics Settings > Advanced tab**, or else the custom textures won't load.

4. Next, set the "**Internal Resolution**" in the Graphics Settings to **a higher value than the default 1x** (start with 2x and increase from there, if it starts to lag lower the internal resolution again).

5. You must also make sure to _**DISABLE "Preload custom textures" in the emulator's Graphics Settings**_, since it's known to cause issues with custom textures and might cause stability problems or even crashes.

6. Lastly, you need to **bind your controller inside of the Controller Settings** (this differs depending on which controller you're using, so you need to set the bindings manually to which ever way fits your play-style the best. It's very easy to set this up in the input settings of most emulators, usually also with an "Auto Map" feature which binds the inputs automatically for you).

7. Enjoy!


IMPORTANT: If you want to bind the bottom touch screen to buttons on your controller, MAKE SURE to enable "Use button mapping" inside of the emulator Controls menu > Motion / Touch..., or else the bottom touch screen won't respond to any button inputs!

**NO GAME ROM, EMULATORS OR GAME FILES ARE INCLUDED WITH THIS TEXTURE PACK. DO NOT ASK FOR THEM HERE OR ON DISCORD, OR YOU WILL BE MUTED.**



### For SteamDeck users:
The installation is slightly different, and there are two alternate ways to do it (one is a fair bit simpler than the other):


### Method #1- Using RetroDeck (might no longer work, but in case it works its the easiest method):
[Follow the instructions here](https://github.com/XargonWan/RetroDECK/wiki/Citra%3A-Texture-Packs) on how to install texture packs into RetroDeck (faster and simpler than installing manually). Make sure to disable "Preload custom textures" in the emulator Graphics Settings, or else the game might not start.



### Method #2-
The manual method: Go into desktop mode. First install a 3ds emulator manually (you will need to find and provide this yourself). If you installed an emulator using Flatpak or Emudeck, your directory will be located inside of ~/.var/app/org."emulatorname"."emulator"/data/"emulator-emu" - You must first [right click inside the emulator directory > Menu > Check the box for "Show Hidden Files"](https://i.imgur.com/NsIv3yl.jpg) or else you may not be able to access the emulator folder. This will make it possible to navigate to the necessary emulator folder. The rest of the installation is the same as for Linux/MacOS, which you can find above. Make sure to disable "Preload custom textures" in the emulator Graphics Settings, or else the game might not start.

​

## For Android users:
The process is very similar to that of Mac and Linux. First download the latest version of a 3ds emulator, install it on your device and try running your game rom in it to make sure everything is working before installing the texture pack itself. Next, download the 1080p version of the texture pack on your device (the 4K version might not work on some android devices) and extract it using any .zip unarchival app (some android versions have this feature built in, whilst some require a third party app to unzip .zip files). Once that is done, open the texture pack folder and navigate to the user > load > textures folder.

Next, copy the folder called "00040000000EC300" to this location on your device; Internal Storage/"emulatorname"-emu/load/textures

**IMPORTANT: If you are playing the European (PAL) version of the game, you _MUST_ rename the folder from 00040000000EC300 to 00040000000EC400 or else the custom textures won't display!**

Now finally, enable the "Load Custom Textures" option inside the emulator Graphics Settings. Then set the "Internal Resolution" in the Graphics Settings to a higher value than the default 1x (start with 2x and increase from there, if it starts to lag lower the internal resolution again). Then start the game. It should say "4K" on the title screen, that's how you know it's working. Enjoy!


If you encounter any issues with the texture pack please post them on [Discord](https://discord.gg/zk9Ypke)!
 

Enjoy!

​

## How do I get the game rom?

No game assets, roms, keys, emulators or other associated files are distributed with this texture pack for legal reasons. You need to provide the game rom yourself if you wish to emulator the game. The conventionally legal way is to dump the game rom yourself from your own 3DS or 2DS console (you can easily find more information about this subject online).



# F.A.Q (Frequently Asked Questions):

## The game crashes on startup! ("A fatal error occured" or something similar to that)

This can occur for various reasons:

* Generally, this error is most often caused by the save data folder being located too far into other folders, causing the character limit in Windows to get exceeded when the game is trying to load or save data. Try moving the whole texture pack folder to your desktop or some other folder close to the root of the drive and see if that fixes the issue!

* If that doesn't fix the problem, try uninstalling any other mods you may have installed.

* Check if “Preload Custom Textures” is enabled. If it is, try disabling it.

* If you’re using an NVIDIA Graphics Card, try updating your Graphics Card drivers through NVIDIA GeForce Experience.

* Try lowering the internal resolution in the Graphics Settings in the emulator.

* Try disabling “Load Custom Textures” in the Graphics Settings.

* **If you are using ReShade AND you have an AMD Graphics Card, that could also be the reason.** There appears to be be some kind of compatibility issue with Reshade and 3ds emulators at the moment, which results in games crashing whenever Reshade is installed. _**One workaround has been found**_ for this issue so far: You need to re-install ReShade, but this time select _**"DirectX11/12"**_ during the installation process instead of Vulkan when installing it. The emulator should still be set to use Vulkan in the graphics settings. This has been reported to fix the issue for some.

* If nothing else works, please get in contact with me either through [Patreon Private Messages](https://www.patreon.com/henrikomagnifico) or on [Discord](https://discord.gg/henriko-magnifico-official-discord-246959068298608640).

​## Set a custom emulator icon (highly recommended):

You can easily replace the icon of any program you wish using a freeware tool called [ResourceHacker](https://www.angusj.com/resourcehacker/). It's old, and the website feels a bit sketchy, but the tool is clean and works really well. Simple start the tool and load the .exe you want to replace the icon for inside the tool, then navigate to the "Icon" folder, and right click the icon in the list (or several, if there are multiple). Select "replace icon" and select the icon (.ico, you can convert a .png into a .ico file for free using a plethora of free online tools out there) on your PC you want to use. Then save! Just because I'm cool like that, [here's an icon I've made myself you can use which has an appropriate theme](https://drive.google.com/drive/folders/17flbmD-ttUo0F6nMRs5yypOXp8Qa25Wy?usp=sharing).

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