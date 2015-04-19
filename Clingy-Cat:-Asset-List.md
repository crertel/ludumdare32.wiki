Some major guidelines:

* Art is handled on spritesheets (power of 2)
* Assets have named animations, with frames and durations: 
* Scene assets will be 900px wide x 600x tall

### Room definitions
```json
{
    "type": "room",
    "name": "kitchen",
    "path" : "/rooms/kitchen.png",
    "objects": [
                            { "name": " sink", "x": 12, "y": 12 },
                            ...
                      ],
    "portals":[
                        { "to": "bedroom", "sprite": "door3", "x": 12, "y": 12},
                        ...
    ]
}
```

### Sprite definitions
```json
{
    "type": "sprite",
    "name": "cat",
    "path" : "/anims/cat_sprites.png"
    "animations": {
                                "walk" :  [
                                                    { "x": 0, "y": 0, "w": 64, "h": 64, "dt": 200},
                                                    { "x": 0, "y": 0, "w": 64, "h": 64, "dt": 200},
                                                    { "x": 0, "y": 0, "w": 64, "h": 64, "dt": 200},
                                                    { "x": 0, "y": 0, "w": 64, "h": 64, "dt": 200},
                                                    { "x": 0, "y": 0, "w": 64, "h": 64, "dt": 200}
                                                ], ...
                            }
}
```

### Sound definitions
```json
{
    "type": "sound",
    "name": "cat_mew",
    "path" : "/sounds/cat_meow.ogg"    
}
```

Assets:

*Characters*
* Cat
    * Walking
    * Opening Mouth
    * Hunched + Butt wiggle
    * Flip over on belly
    * Taking Shit
    * Coughing up hair ball

* Owner
    * Walking
    * Standing Desk
    * Writing on Computer
    * Yawning
    * Getting coffee

* Objects
    * Cat shit
    * Hair ball
    * Glass
    * Music Notes
*Environment*
* Wall tile
* Floor tile

