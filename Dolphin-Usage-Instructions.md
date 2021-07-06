The first time you run DorsalVR, it will create a folder for your config files; by default, this will be located at `C:\Users\<you>\AppData\LocalLow\MichaelJW\DorsalVR\Config\`. If you run DorsalVR without setting any config options, it will automatically close itself and open this folder on your desktop to make it easy to find.

## A Simple Example

First we need to tell DorsalVR where to find Dolphin itself and Dolphin's own config files. 

Inside that folder, you'll find a file called `default.yaml`. Open it in a text editor and copy the following text into it:

```
%YAML 1.1
---
dolphin:
  exePath: <path to Dolphin.exe>
  configDir: <path to Dolphin's Config directory>
...
```

You need to change `exePath` to point to the actual Dolphin EXE, and `configDir` to point to Dolphin's  `/Config/` folder - that's the folder that contains `Dolphin.ini`, `Hotkeys.ini`, `Qt.ini`, etc. 

**It's worth upgrading to [Dolphin development version 5.0-14382](https://dolphin-emu.org/download/dev/8ca6ffd908aa95ffb5c7665083463c4ea1139b0d/) or higher**, as it offers some substantial improvements to controller input that DorsalVR benefits from. (Thanks Filoppi!)

For example, on my computer, this file looks like:

```
%YAML 1.1
---
dolphin:
  exePath: C:\DolphinEmulator\Dolphin.exe
  configDir: C:\Users\micha\Documents\Dolphin Emulator\Config
...
```

Next we need to tell DorsalVR how to map the controls, where to place the TV, whether to use stereoscopic 3D, and so on. I'll go into the details of that later; for now, we can just import one of the example config files that comes with DorsalVR.

Update `default.yaml` like so:

```
%YAML 1.1
---
imports:
- examples/GamecubeExample.yaml
dolphin:
  exePath: <path to Dolphin.exe>
  configDir: <path to Dolphin's Config directory>
...
```

This tells DorsalVR to load the `GamecubeExample.yaml` config file from the `\examples\` folder - take a look, if you like; you'll see that it, in turn, tells DorsalVR to load various other config files, which you can also dig into.

(Alternatively, you can import `examples/WiiExample.yaml`; this will create a widescreen TV rather than a 4:3 TV, and also map the VR controllers to a Wii Remote and Nunchuk, rather than a GameCube Controller.)

Run DorsalVR again and this time it should stay open; instead of an Explorer window loading on your computer, Dolphin should pop up. It will look strange in VR because the virtual screen is set up to use [side-by-side stereoscopic 3D](https://en.wikipedia.org/wiki/Stereoscopy#Side-by-side) so pop the headset off for a second to choose a file to load. 

The virtual screen should then switch from showing your entire desktop to just the game window, and you should be able to control it using the VR controllers.

## (Coming Soon)

More docs coming soon. In the mean time, take a look at the YAML files in `/examples/` to get an idea of what you can configure. (Note that these files always get overwritten whenever DorsalVR is loaded, so there's no point making any changes to them.)