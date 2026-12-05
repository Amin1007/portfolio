# Rapport final

## Question de recherche
# Marche à suivre projet
## Télécharger les données suivantes:
- 
## Etapes dans QGIS:
1. On veut garder que le canton de Vaud de la couche des cantons. Pour ce faire on applique une *sélection par expression* dans l'onglet du même nom et on rentre : *"name" ILIKE 'Vaud'*.
2. Via l'expression précédente, le canton de Vaud est en surbrillance et avec on utlise l'outil *regrouper* comme couche d'entrée *canton*, on côche les entités sélectionnées et cela nous sort une couche uniquement avec le canton de Vaud.
3. Pour cette étape on va utiliser l'outil *couper* avec les couches : forêt, bâtiments, districts, communes et la couche des lacs pour l'habillage de la carte afin que toutes ces couches soient dimensionnées à celle du canton de Vaud. Exemple : comme couche source on met forêt et la couche de superposition celle du canton de vaud. Puis on répète cela pour chaque couche que l'on veut dimensionnée à la taille du canton de vaud.
4. Pour pouvoir déterminer une distance fictive de propagation du feu autour des forêts il nous faut utiliser l'outil *Tampon*. Comme couche source on met celle des forêts dans le canton de vaud (créee lors de l'étape présédente) avec une distance de 250 mètres. Cette distance a été prise pour que l'on puisse voir un certain impact sur les infrastructures si ces feux se produisaient. Si nous avions pris des distance comme 500 mètres ou même 1 km cela n'aurait pas eu tellement de sens car tout le canton de Vaud serait sous les flammes et l'utilité d'une carte thématique n'aurait servi à rien.
5. Pour déterminer quelles sont les infrastructures touchées par les feux on va utilisé l'outil *séléction par localisation*. Dans la fenêtre qui s'ouvre, on met par exemple dans *séléctionnez les entités depuis* la couche des bâtiments du canton de Vaud puis on clique sur *intersecte* et pour finir dans *En comparant les entités de* on met la zone tampon de 250m puis valider. Cette manipulation mettra les bâtiments touchés en surbrillance et pour en faire une couche on clique sur la couche principale des bâtiments du canton de vaud puis sur *exporter* puis *sauvegarder les entités séléctionnées sous..*.
