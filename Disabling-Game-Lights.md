Version 2.0 includes the ability to disable light object references (that were placed using CK/xEdit).

1. To disable ALL game lights, set `bDisableAllGameLights` to true in `Data/SKSE/Plugins/po3_LightPlacer.ini`

* You can selectively whitelist from lights being disabled. Add the mods or references you want to stay enabled under `[LightWhiteList]`.

```ini
[LightWhiteList]
0x801~Mod3.esl
0x456~Mod2.esp
MyLightingMod.esp
```

2. To selectively disable lights from a certain esp/reference, create an .ini file (name doesn't matter) inside `Data/LightPlacer` folder. Add the mods or references you want to disable under `[LightBlackList]`.

```ini
[LightBlackList]
Skyrim.esm
0x1235~Mod.esm
0x678~Mod2.esp
Dawnguard.esm
```



