# Build and Repair System Mod
- [Release Notes v2.4.5 (2 March 2026)](https://github.com/SKO85/SE-Mods/wiki/Build-and-Repair-System-%E2%80%90-v2.4.5)




# Older release notes (will be moved to own pages for better overview)
## v2.4.4 — 1 Mar 2026

### Bug Fixes

- **Performance:** Skip target block and source scanning entirely when the block is disabled.
- **Performance:** Improved sorting of entities in range to reduce server lag.
- **Sync:** BaR block settings now correctly persist across restarts and relogin sessions, instead of occasionally resetting to defaults.
- **Custom Info Panel:** Removed spurious `(none)` and `(NULL)` entries shown during welding, grinding, and item collection.
- **Welding Sort Order:** Fixed inconsistent sorting and unreliable display of missing items in the welding list.
- **Sound Effects:** Audio for welding, grinding, and waiting now plays at the BaR block's position rather than the player's position.
- **Welding/Idle State:** Reduced unnecessary switching between Welding and Idle states.
  > **Known limitation:** When welding a projected grid where the first block is placed with only a single component, the block briefly enters an Idle state for 1–2 seconds while waiting to collect remaining components before resuming. Further improvement is planned.


## v2.4.2 — Hotfix #2 · 19 Feb 2026
### Bug Fixes

- **Grind priority list not respected in mixed work modes**
  The grind priority list (enabled/disabled block classes) was only correctly applied when work mode was set to *Grinding only*. In *Weld before grind*, *Grind before weld*, and *Grind if welding gets stuck* modes the priority list was ignored. Two root causes were fixed:
  - The `isGrinding` flag was not correctly set for *Grind before weld* mode and during transporting states, causing the wrong priority handler to be used when building the block scan list.
  - Blocks disabled in the grind priority list could still be added as grind targets via the grind color path, which was missing the priority enabled check.

- **Grind order toggle leaves no option selected when switched off**
  Switching off *Smallest grid first* or *Farthest first* left none of the three grind order options selected. Both now fall back to *Nearest first* when turned off.

## v2.4.1 — Hotfix · 19 Feb 2026
* **Ignore Priority List** now defaults to **enabled** on newly placed blocks, restoring the original mod's default behavior.

## v2.4.0 — 19 Feb 2026

### Bug Fixes
* Fixed a crash caused by the log not being closed properly on shutdown.
* Fixed incorrect sorting behavior for **Farthest/Nearest** target modes.

### New Features
* **Ignore Priority Order (Grinding)** — New terminal option to bypass the priority list when selecting grind targets.
<img height="300" alt="image" src="https://github.com/user-attachments/assets/57d713f3-fea4-4fff-b509-ed48c067a012" />

* **Ticking Sound Toggle** — New terminal switch to silence the ticking sound played when BaR is unable to weld/grind (e.g. blocked action, full inventory).
<img height="300" alt="image" src="https://github.com/user-attachments/assets/aee2d133-a046-4734-9a76-73adb81a4f8f" />

* **`DisableTickingSound` config option** — New option available in the `ModSettings.xml` file. Set to `true` to globally disable the ticking sound for all players at all times.

### Performance
* Improved target scanning efficiency to reduce lag on multiplayer servers.

## v2.3.1 - Update 11 Dec 2025
* Fixed issue with priority lists for enabled/disabled block types. Issue: https://github.com/SKO85/SE-Mods/issues/101

## v2.3.0 - Update 10 Dec 2025
* Creative Mode is back! - The BaR will weld stuff in Creative Game mode without having components available as this was so in the original mod.

## v2.2.6 - Update 24 Nov 2025
* Fixed issue for pulling components/items from Sorters, Connectors and Grinder-blocks.

## v2.2.5 - Update 14 Oct 2025
* Check if grid is in preview mode (copy-paste/creative placements) and skip scanning those grids until placed in the world.
* Check if grid value for Editable is set to false. In that case grids cannot be adjusted so Welding and Grinding is disabled for that grid.
* Check if grid value for DestructibleBlocks is false or Immune is set to true. In any of those cases, grinding is disabled for that grid.

> **NOTE**: Some server use the '**ALE PCU Transferrer**' plugin for **Torch** where the command `!protect` is available to protect a grid from welding/grinding. When that command is used, the grid has specific flags being set. In that scenario the BaR still tried to weld/grind the target grids. This update should prevent that behavior now. To be able to grind/weld stuff again on that grid, use the `!unprotect` command.


## v2.2.4 - Update 14 Oct 2025
* Fixed the mistaken double button and missing Janitor Grind Neutrals button.
* Fixed German translation for 'Aktivieren' and 'Deaktiveren' to shorter text to fit the button size.

## v2.2.3 - Update 13 Oct 2025
* Replaced all checkboxes, except Help Others, with On-Off-Swtiches to provide more room for longer texts with translations.
* Texts and Tooltips info is wrapped to max number of characters per line to make it better readable.
* Fixed issue for welding/grinding when grids are protected with plugins or when grids are in preview mode when doing copy-paste in creative or as an admin. Those grids will be skipped and they will not be scanned for target blocks. For example when using the `!protect` command of the ALE-PcuTransferrer plugin.

## v2.2.2 - Update 9 Oct 2025
* Fix to avoid draining resources when welding projected blocks is not possible in some way.

## v2.2.1 - Update 2 Oct 2025
* Fixed issue that does not allowing grinding owned grids within Admin Safe-Zones for blocks without ownership. Safe-Zone checks now check relation between player (owner) of attacking BaR block with the target block the correct way.
* Fixed issue showing mod initialization error in info panel after reconnect to server.

## v2.2.0 - Update 1 Oct 2025
* Fixed welding projected grids when using multigrid-projection plugin.
* Updated `/nanobars -help` command to provide only required info and links to GitHub pages: help, issues, and for discord.
* Removed command `-cpsf` - Use `-cwsf` only to create a ModSettings.xml file locally and if you need it on a server, copy it there, modify the required settings and restart your server.
* Fixed typo in texts 'further' to 'farther'.
* Added mod-settings option `DeleteBotsWhenDead` to define if bots (Wolves, Spiders) should be deleted or not after their inventory is empty. This was already the case with the original mod. Default: true - to keep backwards compatible. You can override this in the ModSettings.xml file if you need this otherwise.
* Added cache for getting blocks from grids to avoid too many unnecessary calls.
* Fixed priority sorting when scanning for target blocks by type and distance.
* Block-scan cap limit increased to 256 blocks for welding and grinding targets per BaR. If caps are reached, the scanning for new welding/grinding blocks will stop. This improves performance and reduces lag on servers.
* Fixed resetting deformations on damaged blocks when detected.
* Added a message in the info panel of the BaR block in the control panel to indicate an error if the mod has not been downloaded correctly on servers. In many cases, especially on Dedicated Servers, mods are sometimes not fully downloaded due to an error with Steam. The server starts with a partial mod, which can result in issues and incorrect behavior of the mod.

## v2.0.0 - v2.1.1 Sep 2025 (Major Update)
* Large code-refactory based on original mod code.
* Added option to enable checks for Safe-Zone grinding, welding and building projections. Default: enabled. Can be disabled in the ModSettings.xml config.
* Added option to enable checks for Shields when using the Shields Mod. Default: enabled. Can be disabled in the ModSettings.xml config.
* Stability and performance improvements.
* Added config option to disable reputation loss when grinding other factions and NPC's. Default is enabled which results in same behavior when you manually grind any enemy or neutral faction grids.
* Fixes for grinding-checks in Safe-Zones. Prevents grinding enemies in safe-zones you or your faction does not own. Allows grinding within own safe-zones when options are enabled in the safe-zone panel.
* Notification in the control panel info when in Safe-Zone and when a Safe-Zone option is disabled.
* Added caching for several heavy calls to improve overall performance and less heavy API calls in the game. Should also improve sim-speed on servers in multiplayer scenarios.
* Temp removed Auto-Power-Off for now. A rework is planned where players can disable this option.
* Temp removed checks for tracking moving grids.
* Note: as cache is introduces for some heavy calls, safe-zone detection of grids going in or out can be delayed up to 10-15s.

## v1.7.0 – 9 Sep 2025 (Major Update)

This update brings major improvements to **performance, stability, and flexibility**, especially for multiplayer environments.  

### Highlights
* **Performance & Stability**
  * Significant optimizations for multiplayer servers: less lag, smoother sim-speed, and more parallel task handling between BaR blocks.  
  * Reduced scanning time and minimized client–server data syncing, lowering overall network load.  
  * Fixed a critical performance issue when BaR blocks had **full inventories**.  
  * Added caching in key areas to cut down on API calls.  

* **Gameplay & Features**
  * Idle BaR blocks can now automatically switch to other tasks (**Weld / Grind / Collect**) if the assigned job is temporarily unavailable. This prevents downtime while waiting for other BaRs to finish.  
  * Added a cap on the number of effects in single-player sessions and reduced effect sizes for better performance.  
  * Improved network communication using the new API.  

* **Block Options**
  * **Auto-Power-Off** is no longer forced in the block’s control terminal. You can now disable it if desired (still enabled by default on newly placed blocks).  
  * Added a **shield check** option in the configuration. Enabled by default for backward compatibility.  

* **Localization**
  * Added **Polish translation** (Thanks to [S.T.A.L.K.E.R]).  




## v.1.6.11 - Update 13 Jun 2025
* Fixed TimeSpan Interval Exceptions that are logged in some use-cases.
* Improved performance when checking Safe-Zone welding/grinding targets.
* Added info when Shields are Up. Now notifies in the Control Panel if they are active: "Shields Active: Grinding disabled!" - Grinding with Shields Up was not allowed due to abuse on multiplayer servers where players were grinding enemy grids/ships while being protected by shields so enemy/players could not always defend themselves. If you need to grind a target ship/grid, then you need to lower your Shields first. This was already like this in the mod, but for many unclear why the BaR was not grinding in those cases. 

![image](https://github.com/user-attachments/assets/278bf750-bba7-4747-9e16-84200fe7b6b2)

## v.1.6.10 - Update 11 Jun 2025 (Update 2)
* Fixed welding to functional for some blocks not reaching that level.
* Fixed timer issue not being shown correctly in some cases.

## v.1.6.9 - Update 11 Jun 2025
* Fixed issue grinding enemy grids within Safe-Zones
* Added check for welding within Safe-Zones to only allow this when a Safe-Zone has these options allowed.

## v.1.6.8 - Update 24 May 2025
* Fixed bug with async task-queueing that caused servers to crash in some cases.
* Fixed control-panel custom info update.

## v.1.6.7 - Update 23 May 2025
* Fix where BaR blocks stop working after idle time has been reached.

## v.1.6.6 - Update 20 May 2025
* Modified grinding behavior for moving grids back to disabled for the default settings. Admins on servers can override this if needed to prevent grinding abuse on multiplayer servers. After many complains from Single Player gamers, I have decided to turn the settings around. So by default it is allowed to grind enemy/other grids when in motion.
* Fixed a few steps where grinding might be bugged.

## v1.6.5 - Update 20 May 2025
* Fixed issue with freezing when welding/grinding and where the BaR does not execute new tasks after a while.

## v1.6.4 - Update 19 May 2025
* Fixed Object-reference issues that were logged. The checks should be correct now. Happend for BaR that were set to Grind/Weld only.

## v1.6.3 - Update 19 May 2025
* Added `/nanobars -help` command for info and help.

## v1.6.2 - Update 18 May 2025
* Added info on config command for creating `ModSettings.xml` - See [Configuration File](https://github.com/SKO85/SE-Mods/wiki/Configuration-File)
* Fixed issue with grinding Neutral grids/blocks.
* Modified interval for scanning grids/blocks to reduce lag (performance fixes)
* Included several additional checks to limit number of blocks to sync (should reduce lag on servers) - Set to max 30 blocks per check now.
* Assigning grinding/welding tasks to specific blocks to reduce sync-issues (max 30 welding/grinding tasks for now in a BaR clustered area)

## v1.6.1 - Update 16 May 2025
* Added support for configuration via file. For more details, see: [Configuration File](https://github.com/SKO85/SE-Mods/wiki/Configuration-File)
* Added option to configure whether Power Off on Idle is forced. Default: `true`.
* Added option to configure the interval for Power Off on Idle. Default: `15` minutes.
* Added option to configure whether grinding enemy grids is allowed while in motion. Default: `false`.
* Fixed unnecessary check in grinding behavior. Should reduce spikes a bit when having large grids on the server.

## v1.6.0 - Update 16 May 2025
* Grinding behavior modified to handle abuse on servers. Read more about this on: [Grinding Abuse Info](https://github.com/SKO85/SE-Mods/wiki/Abuse-Handling-of-BaR-blocks#grinding-abuse)
* Auto-Power-Off is now always enabled and will power-off the block if idle for 15 minutes. This will be later made configurable server-side if admins want to allow this for players to set or not. For now, it is forced.
* Fixed placing the block in the right categories (Large Blocks, Small Blocks, Tools). You can now find the block in here.
* Removed block category Dummy Industries.
* Reduced PCU from 200 to 100 per block.

## v1.5.2 - Update 15 May 2025
* Stability and Cleanup
* Removed shared cache for grid-scanning. Will add another solution for this in a new update to improve performance a bit.

## v1.5.1 - Update 12 May 2025
* Fixed several issues with not welding armored blocks that are projected.
* Fixed several property types that were used incorrectly which caused issues with the queueing script.

## v1.4.0 - Update 06 May 2025
* Efficiency update where welding and grinding tasks are assigned to specific BnR when multiple are available. This is more efficient to avoid duplicate checks in the code and is faster where BnRs are used more efficiently.
* Assigning welding tasks to specific blocks is disabled when the Help Other option is on.
* Optimized search functions of welding/grinding blocks to reduce lag.
* Fixed power consumption calculations. BnRs powered off now use 0W power. When idle, they use 50kW which draws power from your grid.
* Included an **Auto Power Off when Idle** option to shutdown the BnR block when idle for more than 10 minutes. On servers and where many blocks are used, this will reduce lag as no tasks are performed when powered off. By default this is enabled, but you can disable if you don't want this.
* Fixed integrity checks when welding with the option **Weld to Functional Only**.

## v1.3.2 - Update 05 May 2025
* Using Memory-Safe types for Terminal properties. Required to fix the Queuing Script.

## v1.3.1 - Update 11 April 2025
* Code changes for improved maintenance.
* Fixed several memory-leak issues.
* Fixed power availability and usage checks.
* Removed unnecessary state information showed in the terminal.
* Modified warning sticker on block.
* Added several block types to recognize that are included in later updates of the game and DLC's.
* Adjusted resource requirements for the block. Should be less expensive and should be lighter in weight now.
