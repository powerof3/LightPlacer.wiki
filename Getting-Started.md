# Getting Started

JSON files must be placed in `Data/LightPlacer` folder, eg. `Data/LightPlacer/YourMod/File1.json` or `Data/LightPlacer/Mod2.json`.

They should follow this format:

```
[
  {
    // objects or effects to attach lights to
    "models": [ "" ],		    // full model path to object OR
    "addonNodes": [ 0 ],	    // addon node index OR
    "visualEffects": [ "" ],	    // effectshader/art object formID/editorID OR

    // lights
    "lights": [
      {
        "whiteList": [""],	    // (optional)
        "blackList": [""],          // (optional)
        "points": [[0,0,0]],        // (points OR nodes) points to attach lights to
        "nodes": [""],              // (points OR nodes) nodes to attach lights to

        // light properties
	"data": 
          {
            "light": "",	    // (required) light bulb formID/editorID
	    "color": [0, 0, 0],	    // (optional) override lightbulb color
	    "radius": 1.0,	    // (optional) override lightbulb radius
	    "fade": 1.0,	    // (optional) override lightbulb fade/brightness
            "offset": [0, 0, 0],    // (optional) offset position when positioning lights
	    "emittanceForm": "",    // (optional) external emittance form
	    "conditions": [""],	    // (optional) conditions to turn on/off lights when needed
	    "flags": "",	    // (optional) flags used by Community Shaders
	    "colorController": {}   // (optional) animated color controller.
	    "radiusController": {}, // (optional) animated radius controller.
            "fadeController": {}    // (optional) animated fade controller.
	}
      }
    ]
  }
]
```
## Objects and FX

You can select what objects to add lights to using **models** OR **addonNodes** OR **visualEffects**.
### models
- Full model path to object/armor/weapon/creature.

```json
  {
    "models": [ "effects\\fxfirewithembers01_lite.nif", "weapons\\steel\\1stpersonsteelsword.nif" ],
    "lights": []
  },
```
### addonNodes
- [Addon Node](https://ck.uesp.net/wiki/AddOnNode) index. Light Placer will attach lights to all addon nodes with this index found in the nif, eg. candle flames in candles/lanterns.

![Imgur Image](https://i.imgur.com/nVlpM2t.png)
```json
  {
    "addonNodes": [ 49 ],
    "lights": []
  },
```

### visualEffects
- Effect Shader or Art Object ID eg. `"EnchShockFXShader"`,`"0x1234~MyCoolSpellMod.esp"`. This is for spell art or hit effects.

```json
  {
    "visualEffects": [ "EnchShockFXShader" ],
    "lights": []
  },
```

### whiteList/blackList
(optional) whitelist or blacklist lights from attaching to an object reference based on
1. Model Path (only for `addonNodes` or `visualEffects`)
2. Parent cell (formID/editorID)
3. Worldspace (formID/editorID)
4. Location (formID/editorID)

```json
"addonNodes": [ 49 ],
"lights": [
  {
	"whiteList": [
	  "clutter\\candles\\candlehornchandelier01.nif",
	  "clutter\\candles\\candlehornchandelier02.nif",
	  "WhiterunDragonsReach"
	]
  }
```
This config attaches lights to chandeliers in Dragonsreach. All other objects with the same addonNode will be skipped.

## Light Placement

Lights can be attached to points **OR** to any node or shape inside the nif. 

Select either `points` **OR** `nodes` (not both!).

```json
  {
    "models": [ "effects\\fxfirewithembers01_lite.nif" ],
    "lights": [
      {
        "points": [ [ 0, 0, 7.630745 ] ],
        "data": {}
      }
    ]
  }
```

```json
  {
    "models": [ "effects\\fxfirewithembers01_lite.nif" ],
    "lights": [
      {
        "nodes": [ "glow04" ],
        "data": {}
      }
    ]
  }
```

## Light Properties