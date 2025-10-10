## LogLP (`logLP`)

List all lights attached to the selected reference's 3D.

## ToggleLP (`tlp`)

`tlp 0` toggles all lights.

`tlp 1` toggle all debug light markers. Debug markers should be first enabled in Data/SKSE/Plugins/po3_LightPlacer.ini.

Selecting a reference using the console and running this command will toggle lights/markers for that specific reference only.

## ReloadLP (`ReloadLP`)

Reloads LP configs, updating all objects with attached lights.

Changes to existing LP entries will take effect immediately. Adding new LP entries may require objects to be manually disabled and re-enabled (`disable`/`enable`).