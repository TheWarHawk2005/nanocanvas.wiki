Sprites are the main entities in every NanoCanvas game. Define and describe them in a Game.Sprites object in your main file.
```js
Game.Sprites = [
    {
        'name': {
            'class': 'class',
            'costumes': ['asset0.png', 'asset1.png'],
            'width': 16,
            'height': 16,
    }
]
```

### Properties
Within the Game.Sprites object each sprite will have its own properties. Any number can be defined, but the following are used within the NanoCanvas framework.

#### Class
The `class` property can be used to describe groups of multiple sprites. 

#### Costumes
The `costumes` property must be an array. Each item should be a file name relative to the `assets` folder. `C:// ... /assets/<filename>`

#### Width
Defines the visual width of the sprite in pixels

#### Height
Defines the visual height of the sprite in pixels