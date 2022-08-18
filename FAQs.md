(Presently, in no particular order. Heavy WIP, information here is subject to change)

## What differences exist between plugins and mods?
At a high level, mods (specifically [NeosModLoader](https://github.com/neos-modding-group/NeosModLoader) mods) extend the functionality of NeosVR by adding and executing arbitrary code on the Neos Client. This process is inherently limited, as one is only able to make modifications locally. 

Plugins differ in the sense that you can manipulate both the client and network - thus facilitating the use of custom LogiX nodes, custom components, and much much more.

## How do I install NeosPlus?

The following instructions apply to the Steam version of Neos. Instructions for Linux, etc. will be provided at a later date:

1. Download [NeosPlus.dll](https://github.com/Xlinka/NeosPlus/releases/latest/download/NeosModLoader.dll) to Neos's Libraries folder. This is located in `C:\Program Files (x86)\Steam\steamapps\common\NeosVR\Libraries` for a default install.
1. Add the following to Neos's [launch options](https://wiki.neos.com/Command_Line_Arguments): `-LoadAssembly Libraries\NeosPlus.dll`, taking into account the path and capitalization of the file.
1. Start the game. If you want to verify that NeosPlus is running, check your logs or contacts page - incompatible sessions will be highlighted pink. You can find your logs folder under `C:\Program Files (x86)\Steam\steamapps\common\NeosVR\Logs` for a default install.

