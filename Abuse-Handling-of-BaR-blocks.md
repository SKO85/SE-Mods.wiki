# Grinding Abuse
To prevent abuse where BaR blocks are used as improvised grinders—such as grinding down enemy ships during an attack or using them to damage enemy bases while mounted on your own ship—the grinding behavior has been adjusted:

* Movement Restriction: Grinders will no longer function against non-friendly or unowned grids while your ship is in motion. You must come to a complete stop to use them on enemy, neutral, or unowned targets.

* Anti-Ram Protection: BaR blocks will not grind incoming ships if the target is moving. Once the approaching grid stops, the BaR system will recognize it as a threat and begin grinding it down.

```diff
- Default changed to disabled. Admins need to configure the ModSettings.xml file if they want to disable grinding grids in motion to prevent abuse. 
- Modified back to disable because many Single Players were complaining against it :)
```

# Configuration
You can override this setting in the ModSettings.xml file. See documentation [Configuration File](https://github.com/SKO85/SE-Mods/wiki/Configuration-File)