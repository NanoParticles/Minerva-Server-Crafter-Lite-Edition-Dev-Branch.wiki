
## Core Program

+ Added Instance-base structure
* Modified how saving to properties.json works. The old json model was based on what the server directory was set to. Saving is now based on what the instance is set to*
+ Added auto-updates at boot for server types
* Modified launching a server to fit the instance based structure.
- You can still launch a server from the server directory**
+ Added support for Curseforge Modpacks(by a technicality)***
+ Added updater for Minecraft Server Crafter
- Removed altdialog.py
+ Added proper implementation of backwards compatibility to historical versions of Minecraft that affected the server.properties(kinda)****  

## properties.json

- Removed old model
+ Added Identifiers to work with the Instance-based structure
+ Added pointer for exiting the program to point to what was the last instance loaded
+ Added Identifiers to determine which instances are vanilla or modded
+ Added versioning for every user created instances
+ Added Identifier for the properties data per instances-bases

## mcsc_data.db

+ Added Tables for version updates
+ Added Tables for Instances
+ Added InternalData for Minecraft Server Crafter
+ Added Tables for Curseforge Modpacks

## Footnotes

* Autosaving is included in the change*
* Must be created as an Instance first**
* Must obtain Modpack from the Curseforge Website or the Curseforge Launcher***
* Settings from snapshots that are under a different name or removed in the final release won't be saved in the current state of the backwards compatibility feature. This is subject to change at a later date****