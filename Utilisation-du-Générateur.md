Exemple de code utilisant le générateur :

``` C#
// Création du générateur
Generator g = new Generator ();

// Chargement des composants PUIS des blocks à partir de leur fichier de définition
g.AddComponent (@"../../test-files/component.json");
g.AddBlock (@"../../test-files/block.json");

// Récupération des Blocks chargés
List<Block> blocks = g.GetBlocks ();
```