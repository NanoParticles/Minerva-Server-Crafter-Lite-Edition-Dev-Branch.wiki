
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
* Program is now thread dependent to avoid GUI hangs. At boot, version updates are in its own thread to process data. While a server is running, 4 threads are being used. One for GUI updates, One for the minecraft server, One for the output of the minecraft server, and one for the input of the minecraft server(when available). When the data is done processing, it terminates that thread automatically and frees up a thread. When available, a return code is given and you will be notified what the return code is. For simplistic, return code of 0 is good. If you dont get that return code, drop it on the issues tracker.
* Database connection to the mcsc_data.db no longer opens on the main thread. Its now created when its needed per function, then process the data queries and handles cursor and database connection termination independently within the function
* Modified core functions
* Renamed core functions for clarity purposes
+ Added a generic Curseforge Modpack Support logic. You can provide a custom modpack zip archive and the program automates everything, or you can search for an official modpack. For a detail explaination, go to the wiki page for this update.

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
* Settings in the server.properties from snapshots that are under a different name or removed in the final release won't be saved in the current state of the backwards compatibility feature. This is subject to change at a later date****
