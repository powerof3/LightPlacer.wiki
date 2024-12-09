* Shadow casting lights require a shadowcaster lightbulb form, `Shadow` flag, and`shadowDepthBias` to prevent shadow striping.

* These lights should be used **sparingly** - always limit it to a particular object reference using `whitelist`.

```json
[
  {
    "models": [ "effects\\fxfirewithemberslogs01.nif" ],
    "lights": [
      {
        "whiteList": [ "0x00DCC21" ],
        "points": [ [ 0, 0, 50 ] ],
        "data": {
          "light": "WRFireLightShadow01",
          "radius": 768.0,
          "fade": 5.0,
          "shadowDepthBias": 26.00,
          "flags": "Shadow"
        }
      }
    ]
  }
]
```
