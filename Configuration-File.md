# Note:
> * For suggestions on config options, use the Issues/Discussions tab on this GitHub page.

# Location of the file (`ModSettings.xml`).
## Solo - Local Single Player Game
When you play offline and would like to override some default mod-settings, you need to create the `ModSettings.xml` file. To do this, follow these instructions:
1. Go into the game and load the world you are playing as usual.
2. When loaded, type the following command to create the configuration file: `/nanobars -cwsf` . This should create a file for you.
3. You should see a chat message like this:

<img width="611" height="70" alt="image" src="https://github.com/user-attachments/assets/b433d5a6-2311-49d5-a679-0d1634574ce5" />


4. Depending on the mod-version you use the path of the folder should be something like:

> - `C:\Users\[USERNAME]\AppData\Roaming\SpaceEngineers\Saves\[######]\MyWorldName\Storage\SKO-Nanobot-BuildAndRepair-System_SKO-Nanobot-BuildAndRepair-System` 
> - `C:\Users\[USERNAME]\AppData\Roaming\SpaceEngineers\Saves\[######]\MyWorldName\Storage\SKO-Nanobot-BuildAndRepair-System-Original_SKO-Nanobot-BuildAndRepair-System`
5. In the folder, you should be able to find the `ModSettings.xml` file. It should look something like this:

![image](https://github.com/user-attachments/assets/e0e51cbb-a9dd-43a3-9d71-b2c94bfbf0cd)

6. Open the file in a text-editor, like Notepad++, and change the settings you want (see further bellow for details on the properties).

> **IMPORTANT**:
```diff
- You need to restart the session after changes are done in the config file for them to work. 
- Don't forget to save your file first :)
```

## Torch Server - Server-Side Configuration
On dedicated servers with Torch, the `ModSettings.xml` file should be placed in `[TorchPath]\Instance\Storage\<Nanobot-Mod-Folder....>\ModSettings.xml`. An example file can be created from a local game or copy the one provided on this page.

> **IMPORTANT**:
```diff
- You need to restart the server after changes are done in the config file for them to work!
```

### Example: 
![image](https://github.com/user-attachments/assets/e36c2816-940d-46ef-87c5-ace114343d24)

# Content and description of `ModSettings.xml` configuration
> NOTE: The content of the ModSettings.xml file is the same as the original mod with a few additions.

Additions in the config file:
* `SafeZoneCheckEnabled`: Indicator if the mod should do the safe-zone checks to avoid grinding/welding etc. when this is not allowed by the Safe-Zone. Default: `true`.
* `ShieldCheckEnabled`: Indicator if the mod checks for the Shield-mod and if the grid or target blocks are protected by a shield. Default: `true`.
* `DecreaseFactionReputationOnGrinding`: When enabled, it will reduce the reputation with the faction owning the grid you're grinding down. This is the same behavior as if you would grind by hand with the grinding-tool. If you wish to disable this behavior, set it to `false`. Default: `true`.
* `DeleteBotsWhenDead`: When wolfs, spiders, etc die, their inventory will be looted. When the inventory is empty, the bodies will be removed by default. To modify this behavior, set the value to `false`. Default: `true`.
* `DisableTickingSound `: To force disable the ticking sound for everyone you can set this option to `true`. If not set, the players will have the possibility to disable this in the terminal of the block if they want to.