## v1.5.2 - Update 15 May 2025
- Stability and Cleanup
- Removed shared cache for grid-scanning. Will add another solution for this in a new update to improve performance a bit.

## v1.5.1 - Update 12 May 2025
- Fixed several issues with not welding armored blocks that are projected.
- Fixed several property types that were used incorrectly which caused issues with the queueing script.

## v1.4.0 - Update 06 May 2025
- Efficiency update where welding and grinding tasks are assigned to specific BnR when multiple are available. This is more efficient to avoid duplicate checks in the code and is faster where BnRs are used more efficiently.
- Assigning welding tasks to specific blocks is disabled when the Help Other option is on.
- Optimized search functions of welding/grinding blocks to reduce lag.
- Fixed power consumption calculations. BnRs powered off now use 0W power. When idle, they use 50kW which draws power from your grid.
- Included an **Auto Power Off when Idle** option to shutdown the BnR block when idle for more than 10 minutes. On servers and where many blocks are used, this will reduce lag as no tasks are performed when powered off. By default this is enabled, but you can disable if you don't want this.
- Fixed integrity checks when welding with the option **Weld to Functional Only**.

## v1.3.2 - Update 05 May 2025
- Using Memory-Safe types for Terminal properties. Required to fix the Queuing Script.

## v1.3.1 - Update 11 April 2025
- Code changes for improved maintenance.
- Fixed several memory-leak issues.
- Fixed power availability and usage checks.
- Removed unnecessary state information showed in the terminal.
- Modified warning sticker on block.
- Added several block types to recognize that are included in later updates of the game and DLC's.
- Adjusted resource requirements for the block. Should be less expensive and should be lighter in weight now.
