Journée 1 - 18/02/2016
* Initiation du projet 
  - Création du projet sur Github
  - Création de la solution .Net
  - Mise en place des environnements de travail avec MonoGame
* Formalisation des Modèles
  - Réflexion sur le système de classes a implémenter ("Component";"Block";"Level")
  - Rédaction des croquis des modèles

Journée 2 - 25/02/2016 - Objectifs à atteindre : 
* Avoir un personnage opérationnel (Déplacement 4 directions, Collisions)
* Créer les "Component" de base
* Créer des "Block" (MOC)
* Implémenter le chargement des données ("Component";"Block")
* Avoir un générateur de couloirs
* Créer un projet WPF pour l'édition de "Block" avec des "Component"


Journal du capitaine - Jour 2 - Entrée 1 :
![editor-screencap](http://i.imgur.com/Ce1VRqX.png)

L'éditeur de bloc permet de créer des blocs à partir d'une liste de composants enregistrés en base de données.

Afin qu'il soit terminé, il est nécessaire d'ajouter : 
* La possibilité d'ajouter des composants
* Une fonctionnalité permettant d'exporter un bloc et ses composants affiliés (Ajouté)
* La sauvegarde des blocs en base de données (Ajouté)

Ces fonctionnalités seront ajoutées pendant la journée 3

Le générateur de niveau est constitué de plusieurs parties :
* Le chargement des blocs et components à partir des fichiers de définition. (fait)
* La génération d'un labyrinthe avec un début et une fin. (fait)
* Analyse des blocks pour définir leur traversabilité et pouvoir ainsi correctement choisir quel block placer dans le labyrinthe généré. (en cours)

Journée 3 - 03/03/2016 - Objectifs à atteindre :
* Personnage abouti (Gravité, Action<T>)
* Implémenter l'édition de "Block"
* Génération Dynamique de "Level" en respectant des contraintes relatives aux "Block"

Généreteur simple de niveaux fonctionnel
Reste à intégrer de nouvelles règles de gameplay pour gérer des situations plus complexes.

Journée 4 - 10/03/2016
* Web Editor : 
 - Fin de la sauvegarde des composants et de leurs images
 - La partie Asp.Net a rattrapé son retard sur la partie Symfony

L'edition semble aboutie, l'équipe attaché à l’éditeur a donc pu renforcer l'équipe gameplay.
Nous avons travaillé pour permettre l'injection des sprites issu des composants.
Une fois une solution trouvé et le merge accompli, nous avons mis en place une interface simpliste pour pouvoir lancer le jeux, et recommencer le niveau.






