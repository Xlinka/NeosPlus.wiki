## Installation
1. Place and extract [NEOSPlus.dll](https://github.com/Xlinka/NeosPlus/releases/latest) into your `Libraries` folder. This folder should be at `C:\Program Files (x86)\Steam\steamapps\common\NeosVR\Libraries` for a default install.
1. There are various ways to start Neos and load this dll:
    - Through Steam:
      - add `-LoadAssembly "NEOSPlus.dll"` to your [launch options](https://wiki.neos.com/Command_Line_Arguments). 
    - Through Neos Launcher:
      - Open the NeosLauncher.exe in your Neos installation.
      - Check the NeosPlus.dll under 'Load Extra Libraries'.
1. Start Neos. 

If you want to verify that the mod is working you can check your Neos logs (`C:\Program Files (x86)\Steam\steamapps\common\NeosVR\Logs`), or in the contacts page of your dash check if other users are on a standard build. Incompatible sessions will be highlighted pink.

If using the non-Steam build or Linux, you'll want to follow the instructions [here](https://github.com/neos-modding-group/NeosModLoader/blob/master/doc/neos_standalone_setup.md) and/or [here](https://github.com/neos-modding-group/NeosModLoader/blob/master/doc/linux.md), replacing `NeosModLoader.dll` with `NEOSPlus.dll` where applicable.
