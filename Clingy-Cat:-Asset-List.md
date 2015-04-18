Some major guidelines:

* Art is handled on spritesheets (power of 2)
* Assets have named animations, with frames and durations: 
* Scene assets will be 900px wide x 600x tall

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
* Owner

*Environment*
* Wall tile
* Floor tile

