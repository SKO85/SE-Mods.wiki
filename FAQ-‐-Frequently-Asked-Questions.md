# Mod seems not to work. What should I do and check? How to reinstall it?
1. Exit the game.
2. Check if you are not using a specific game-version. In Steam, under Properties of the game, then Betas, select **None **to ensure you use the latest version.
3. Go to the mod page on Steam and **Unsubscribe** first and wait for about 5-10 seconds for Steam to remove the files.
4. Now **Subscribe** again and wait 5-10 seconds for the files to finish downloading.
5. Start the game.
6. In your mod-list, make sure the mod is placed somewhere at the end of the list so it loads as one of the last mods.
7. If progression is enabled in your game, the BnR block needs to be researched first before you can see it. If progression is disabled, you should see in the list when you search for it like "Build and"...
8. If you're using a custom configuration file `ModSettings.xml`, please check if you are not using the old version. An example config is provided at [Configuration File](https://github.com/SKO85/SE-Mods/wiki/Configuration-File)
9. In some cases, Steam does not download mods correctly and could cause a partial download. In that case, try deleting the mod folder itself and reload the session to see if it downloads it completely.
10. If you're using client and server-side plugins, like Multi-Grid-Projector it is knowns that such plugins can cause issues as in those plugins many game-API calls are being modified. This results in different behavior as in the original API calls. Try disable those plugins to see if the mod behaves as expected. If you find the issue is with a plugin, report this by creating an Issue so we can try fix it.

# I cannot find the block in the list.
* Type in chat: `/nanobars -help`. If you see a window pop-up showing the help info and version of the mod, then it is installed. If not, the mod is not loaded in your game/server.
* See instructions above to ensure you have installed the mod correctly.
* Block should be under categories: Large Blocks, Small Blocks and Tools.
* Check if progression-tree is enabled and if you have researched the block or not. The BaR should be in the tree close to the Welder.
<img width="895" height="263" alt="image" src="https://github.com/user-attachments/assets/6c60ce2f-bc04-4264-9fba-c1a94efa9610" />

# Does this mod work with other versions?
- No, you should not use multiple versions of this mod in your world as this will not work and can possibly break things. Use a single version of the mod.

# Does this mod need to be used aside with the original mod?
- No, this mod replaces the original mod. It uses the same block-type so you can simply remove the old one and add this one instead and you should remain using the BaR blocks in the same saved world.

# Seems to be stuck. What can I do?
* Is the block **powered** and **Enabled** ? :)
* Is the Auto Pull/Push option enabled? Otherwise you will not pull or push components required to weld for example.
* Check the modes of the block? Is it in Fly or Walking mode?
* Check the working mode and try adjust to see if that will fix it.
* Check if adjusting the **Help Others** option helps.
* Check if the inventory is full or are you missing components?
* Does the info in the terminal give you useful info what might be the issue?
* Are you in a Safe-Zone which has not Weld/Grind/Build options enabled?
* Do you maybe have Shields enabled and up? In that case, grinding will not work.
* Are you using a server-side plugin to protect grids like the `!protect` command? Protected grids cannot be welded or grinded.

# The BaR block grinds my own grid. What is wrong?
- You've probably set a grinding color, which is the same as your build color. The BaR then things you want to grind all blocks with that color and starts doing so. Modify this in the BaR block settings.
- Another thing that could be the case is that your grid or blocks on the grid have been transferred to an **enemy **or to **neutral **owner.

# The BaR does not weld the target block. Why?
- Try welding the same block manually with your hand-torch. If that does not work, something might be in the way or you're missing a DLC required for the target block.
- Check if you have the DLC required.
- Check what is in the way. Most often a wheel gets in the way so you cannot weld it manually too. Its a game-bug and not related to the BaR. Fix: remove the thing in the way, let the BaR weld the rest, then weld the block again that was in the way manually or via BaR.
- Do you have a client or server-side plugin enabled, like Multi-Grid-Projector? Disable it and try again. If it works, then it might be related to the plugin as it has a different behavior for welding/grinding as it patches game-API calls.

# What is the difference between the versions of the mod?
* [Nanobot Build and Repair System (Maintained)](https://steamcommunity.com/sharedfiles/filedetails/?id=2111073562) is a nerfed version, where the block requires more resources to build. It is therefore also heavier.
* [Nanobot Build and Repair System - Original Resources](https://steamcommunity.com/sharedfiles/filedetails/?id=3099489876) is basically the same mod as above, but uses the same amount of resources required to build the block as in the original mod. It also contains all fixes and improvements as the other mod. Power consumption is the same. Only the build resources are different.

I started with the first one as a modified mod for my server once. When I saw that the original mod was not being maintained by the original developer, I then created the second one with original resources for the ones who did not want to have an expensive block in their game worlds and servers. The base code of both is the same. The only difference is in the components required to build the BaR.

# Where can I find a working version of the auto-queueing script with these mods?
A fixed version of the original script can be found here: 
[Nanobot Build and Repair System Queuing / Display / Scripting (Maintained)](https://steamcommunity.com/sharedfiles/filedetails/?id=3472701905)

# Can I change settings like range, the auto-power-off option and such?
Yes, some of the configurable options can be modified in a config file. See the documentation for more details: [Configuration File](https://github.com/SKO85/SE-Mods/wiki/Configuration-File)

# Where can I contact the developer?
* Feel free to join me on Discord and ask your questions there in the Help-channel: https://discord.gg/5XkQW5tdQM

# Can I donate for your work?
If you like to donate for my work, you can use the following link:
* [Donate via PayPal](https://www.paypal.com/paypalme/SKO85GAMING)