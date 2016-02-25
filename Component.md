Un Component est l'unité de base de tous les Blocks. Un Block est l'aggrégation de plusieurs Components. Un Component est composé d'une texture et de paramètres physiques.

Un Component : 

```json
{
    "id" : 1,
    "name" : "azertyuiop",
    "texture" : "/this/is/my/texture.png",
    "physics" : {
        "solid": true,
        "traversable" : [
            "left",
            "right"
        ],
        "destructible": true
    }
}
```