Un component est l'unité de base de tous les blocks. Un bloc est l'aggrégation de plusieurs components. Un component est composé d'une texture et de paramètres physiques.

Un component : 

```json
{
    'id' : 1,
	'name' : 'azertyuiop'
	'texture' : '/this/is/my/texture.png',
	'physics' : {
		'passable' : {
			left,
			right
		},
		'destructible': true,
                //...et autres paramètres
	}
}
```