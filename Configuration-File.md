# Location of the file (`ModSettings.xml`).
## Torch Server
On dedicated servers with Torch, the `ModSettings.xml` file should be placed in `<TorchPath>\Instance\Storage\<Nanobot-Mod-Folder....>\ModSettings.xml`. 

**NOTE:** You need to restart the server after changes are done in the config file.

### Example: 
![image](https://github.com/user-attachments/assets/e36c2816-940d-46ef-87c5-ace114343d24)

## Local Single Player Game
When you play offline and would like to change some settings, the `ModSettings.xml` should be located in:
`%appdata%\SpaceEngineers\Saves\<your-save-id>\<your-world-name>\Storage\SKO-Nanobot-BuildAndRepair-System-...`

If it does not exist, create the file.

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
- **AutoPowerOffOnIdleForced**: By default forced to true, which cannot be disabled in the block. If you want this to be enabled/disabled by players, set this to `false`.
- **AutoPowerOffOnIdleMinutes**: The interval in minutes to check for idle state of the BaR. When a BaR block is idle for this amount of minutes, it will be turned off if the option for it is enabled.
- **AllowEnemyGrindingInMotion**: Set to `true` if you want to override the default behavior. It will then grind grids/ships that are in motion. On multiplayer servers this should be kept `false` to avoid grinding abuse enemy or other players grids.

**NOTE: **You need to restart the session after changes are done in the config file.

