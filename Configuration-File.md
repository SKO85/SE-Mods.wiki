# Note:
> * Not all default settings can be modified for the BaR. This is by-design. I can add more settings in the future, when requested by the community and if it fits the purpose of the mod.
> * For suggestions, use the Issues/Discussions tab on this GitHub page.

# Location of the file (`ModSettings.xml`).
## Solo - Local Single Player Game
When you play offline and would like to override some default mod-settings, you need to create the `ModSettings.xml` file. To do this, follow these instructions:
1. Go into the game and load the world you are playing as usual.
2. When loaded, type the following command to create the configuration file: `/nanobars -cpsf` . This should create a file for you.
3. You should see a chat message like this:

![image](https://github.com/user-attachments/assets/0d01ba16-b3aa-45ef-9391-22fc451c956b)

4. Depending on the mod-version you use the path of the folder should be something like (see chat message in game):
> - `C:\Users\[USERNAME]\AppData\Roaming\SpaceEngineers\Storage\SKO-Nanobot-BuildAndRepair-System_SKO-Nanobot-BuildAndRepair-System` 
> - `C:\Users\[USERNAME]\AppData\Roaming\SpaceEngineers\Storage\SKO-Nanobot-BuildAndRepair-System-Original_SKO-Nanobot-BuildAndRepair-System`
5. In the folder, you should be able to find the `ModSettings.xml` file. It should look something like this:

![image](https://github.com/user-attachments/assets/e0e51cbb-a9dd-43a3-9d71-b2c94bfbf0cd)

6. Open the file in a text-editor, like Notepad++, and change the settings you want (see further bellow for details on the properties).

> **IMPORTANT**:
```diff
- You need to restart the session after changes are done in the config file for them to work. Don't forget to save your file first :)
```

## Torch Server - Server-Side Configuration
On dedicated servers with Torch, the `ModSettings.xml` file should be placed in `<TorchPath>\Instance\Storage\<Nanobot-Mod-Folder....>\ModSettings.xml`. An example file can be created from a local game or copy the one provided on this page.

> **IMPORTANT**:
```diff
- You need to restart the server after changes are done in the config file for them to work!
```

### Example: 
![image](https://github.com/user-attachments/assets/e36c2816-940d-46ef-87c5-ace114343d24)

# Content and description of `ModSettings.xml` configuration
```xml
<?xml version="1.0" encoding="utf-16"?>
<SyncModSettings xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
  <DisableLocalization>false</DisableLocalization>
  <LogLevel>Error</LogLevel>
  <Range>100</Range>
  <Welder>
    <WeldingMultiplier>1</WeldingMultiplier>
    <GrindingMultiplier>1</GrindingMultiplier>
  </Welder>
  <AutoPowerOffOnIdleForced>true</AutoPowerOffOnIdleForced>
  <AutoPowerOffOnIdleMinutes>15</AutoPowerOffOnIdleMinutes>
  <AllowEnemyGrindingInMotion>false</AllowEnemyGrindingInMotion>
</SyncModSettings>
```

- **DisableLocalization**: If you want to disable localization and support for different languages.
- **LogLevel**: You can set more logging if you want. By default it is recommended to keep this on `Error`.
- **Range**: This is the radius range used to define the range for the BaR blocks. 100 means a total of 200m (100m*2). You can increase as wanted, but be aware the higher the area of scanning, the more resources are used and more lag might get introduced. Keep at `50` or `100`.
- **Welder.WeldingMultiplier**: Multiplies the speed of the welding.
- **Welder.GrindingMultiplier**: Multiplies the speed of the grinding.
- **AutoPowerOffOnIdleForced**: Indicates if the Power-off on Idle option is disabled in the terminal or not. By default forced to true, which then cannot be modified in the terminal. If you want this to be enabled and players to modify if the BaR blocks should power off on idle, then set this option to `false`.
- **AutoPowerOffOnIdleMinutes**: The interval in minutes to check for idle state of the BaR. When a BaR block is idle for this amount of minutes, it will be turned off if the option for it is enabled. Only effective when the option is set in the terminal.
- **AllowEnemyGrindingInMotion**: Set to `true` if you want to override the default behavior. It will then grind grids/ships that are in motion. On multiplayer servers this should be kept `false` to avoid grinding abuse of enemy or other players grids.

> **IMPORTANT**:
```diff
- You need to restart the session after changes are done in the config file for them to work. Don't forget to save your file first :)
```


