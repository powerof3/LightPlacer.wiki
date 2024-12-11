Lights can be attached to points **OR** to any node or shape (using their name) inside the nif. 

Select either `points` **OR** `nodes` (not both!). 

```json
  {
    "models": [ "effects\\fxfirewithembers01_lite.nif" ],
    "lights": [
      {
        "points": [ [ 0, 0, 7.630745 ], [ 0, 0, -5.09 ] ],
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
        "nodes": [ "glow04", "BSRenderingNode" ],
        "data": {}
      }
    ]
  }
```

## Exceptions

* `points` will not work when attaching lights to armor on actors. Use `nodes` to attach lights to bones eg.

```json
  {
    "models": [
      "clothes\\mageapprentice\\mageapprenticehood_1.nif",
      "clothes\\mageapprentice\\mageapprenticehood_0.nif"
    ],
    "lights": [
      {
        "nodes": [ "NPC Head [Head]" ],
        "data": {}
      }
    ]
  }
```