(Presently, in no particular order. Heavy WIP, information here is subject to change)

## What is a plugin?
Quoting the [Neos Wiki](https://wiki.neos.com/Mod_%26_Plugin_Policy#Plugins):

> Plugins allow you to write arbitrary C# extensions to Neos’ functionality allowing for practically unlimited freedom. You can add new LogiX nodes, new components whatever you want really.

> The only downside is that when you add a plugin to your Neos build you usually cannot join users who do not have this plugin. For now it also makes your Neos “Incompatible” with other users.

## What differences exist between plugins and mods?
Again quoting the [Neos Wiki](https://wiki.neos.com/Mod_%26_Plugin_Policy#Mods):

> ... [mods] let(s) you add modifications to Neos’ standard behavior while also being able to be connected to other users who do not have these modifications. 

To reiterate, mods (specifically [NeosModLoader](https://github.com/neos-modding-group/NeosModLoader) mods) extend the functionality of NeosVR by adding and executing arbitrary code on the Neos Client. This process is inherently limited, as one is only able to make modifications locally. 

Plugins differ in the sense that you can manipulate both the client and network - thus facilitating the use of custom LogiX nodes, custom components, and much more.

## How do I install NeosPlus?

The following instructions apply to the Steam version of Neos. Instructions for Linux, etc. will be provided at a later date:

1. Download [NeosPlus.dll](https://github.com/Xlinka/NeosPlus/releases/latest/download/NeosModLoader.dll) to Neos's Libraries folder. This is located in `C:\Program Files (x86)\Steam\steamapps\common\NeosVR\Libraries` for a default install.
1. Add the following to Neos's [launch options](https://wiki.neos.com/Command_Line_Arguments): `-LoadAssembly Libraries\NeosPlus.dll`, taking into account the path and capitalization of the file.
1. Start the game. If you want to verify that NeosPlus is running, check your logs or contacts page - incompatible sessions will be highlighted pink. You can find your logs folder under `C:\Program Files (x86)\Steam\steamapps\common\NeosVR\Logs` for a default install.

## 

