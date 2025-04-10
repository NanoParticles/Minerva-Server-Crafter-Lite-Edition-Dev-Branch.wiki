
## Core Program

+ Added Instance-base structure
* Modified how saving to properties.json works. The old json model was based on what the server directory was set to. Saving is now based on what the instance is set to*
+ Added auto-updates at boot for server types
* Modified launching a server to fit the instance based structure.
- You can still launch a server from the server directory**
+ Added support for Curseforge API for forge versioning
+ Added updater for Minerva Server Crafter
- Removed altdialog.py
* Program is now thread dependent to avoid GUI hangs. At boot, version updates are in its own thread to process data. While a server is running, 4 threads are being used. One for GUI updates, One for the minecraft server, One for the output of the minecraft server, and one for the input of the minecraft server(when available). When the data is done processing, it terminates that thread automatically and frees up a thread. When available, a return code is given and you will be notified what the return code is. For simplistic, return code of 0 is good. If you dont get that return code, drop it on the issues tracker.
* Database connection to the mcsc_data.db no longer opens on the main thread. Its now created when its needed per function, then process the data queries and handles cursor and database connection termination independently within the function
* Modified core functions
* Renamed core functions for clarity purposes
+ Added Schemas for instances, and for server.properties file
+ Instances has its own config.json, and schemas for data validation. At instance creation, for any minecraft server instance, the schema generation for the instance checks for the server.properties schema. If its not present, the schema is then generated. When enabled, default values, enumeration for lists are considered in the logic when the server.properties file. For validity reasons, defaults.json will be manually updated when changes are made to the server.properties by Mojang.

## properties.json

- Removed old model
+ Added Identifiers to work with the Instance-based structure
+ Added pointer for exiting the program to point to what was the last instance loaded

## mcsc_data.db

+ Added Tables for version updates
+ Added Tables for Instances
+ Added InternalData for Minerva Server Crafter

## Footnotes

* Autosaving is included in the change*
