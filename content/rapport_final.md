# Rapport final

## Question de recherche
- Quels seraient les zones (communes comme bâtiments) les plus touchées lors de feu de forêt dans le canton de Vaud. 
- J’ai choisi cette question de recherche car cette année 2026 a beaucoup été marqué par des feux de forêts majoritairement en France mais aussi en Suisse donc je trouvais intéressant de montrer par un scénario fictif s’il devait y avoir des feux de forêt dans une région (en l’occurrence celle du canton de Vaud pour ce projet) pour voir quelles zones du canton seraient les plus touchées par ces feux. 
## Hypothèse de recherche
 - Certaines zones seront plus touchées que d'autres sur une certaine distance suivant la propagation du feux ainsi que divers bâtiments ou peut-être que non.
## Modèle souhaité :
- Pour la chaîne de prétraitement, celle-ci est faite avec le Modeleur graphique du logiciel QGIS 4.2
- J’ai choisi un modèle de classification pour ce travail afin qu'il soit plus représentatif et démonstartif sur une carte thématique et que sa lecture soit claire et compréhensible. 
# Marche à suivre projet
## Télécharger les données suivantes:
- Couche *Canton*, swissBOUNDARIES3D, swisstopo, vecteur (polygones), https://data.geo.admin.ch/ch.swisstopo.swissboundaries3d/swissboundaries3d_2026-01/swissboundaries3d_2026-01_2056_5728.gpkg.zip, 05.11.2026, EPSG:2056 - CH1903+ / LV95, variable d’entrée
- Cocuhe *Communes*, swissTLMRegio, swisstopo, vecteur (polygones), https://data.geo.admin.ch/ch.swisstopo.swisstlmregio/swisstlmregio_2026/swisstlmregio_2026_2056.gpkg.zip, 05.11.2026, EPSG:2056 - CH1903+ / LV95, variable d’entrée
- Couche *Surface de forêt*, swissTLM3D, swisstopo, vecteur (polygones), https://data.geo.admin.ch/ch.swisstopo.swisstlm3d/swisstlm3d_2026-02/swisstlm3d_2026-02_2056_5728.gpkg.zip, 05.11.2026, EPSG:21781 - CH1903 / LV03, variable d’entrée
- Couche *District*, swissTLMRegio, swisstopo, vecteur (polygones), https://data.geo.admin.ch/ch.swisstopo.swisstlmregio/swisstlmregio_2026/swisstlmregio_2026_2056.gpkg.zip, 05.11.2026, EPSG:2056 - CH1903+ / LV95, variable d’entrée
- Couche *Bâtiments*, swissTLMRegio, swisstopo, vecteur (polygones), https://data.geo.admin.ch/ch.swisstopo.swisstlmregio/swisstlmregio_2026/swisstlmregio_2026_2056.gpkg.zip, 05.11.2026, EPSG:2056 - CH1903+ / LV95, variable d’entrée
- Couche *Lacs*, swissTLMRegio, swisstopo, vecteur (polygones), https://data.geo.admin.ch/ch.swisstopo.swisstlmregio/swisstlmregio_2026/swisstlmregio_2026_2056.gpkg.zip, 05.11.2026, EPSG:2056 - CH1903+ / LV95, habillage de la carte
## Etapes dans QGIS:
1. On veut garder que le canton de Vaud de la couche des cantons. Pour ce faire on applique une *sélection par expression* dans l'onglet du même nom et on rentre : *"name" ILIKE 'Vaud'*.
2. Via l'expression précédente, le canton de Vaud est en surbrillance et avec on utlise l'outil *regrouper* comme couche d'entrée *canton*, on côche les entités sélectionnées et cela nous sort une couche uniquement avec le canton de Vaud.
3. Pour cette étape on va utiliser l'outil *couper* avec les couches : forêt, bâtiments, districts, communes et la couche des lacs pour l'habillage de la carte afin que toutes ces couches soient dimensionnées à celle du canton de Vaud. Exemple : comme couche source on met forêt et la couche de superposition celle du canton de vaud. Puis on répète cela pour chaque couche que l'on veut dimensionnée à la taille du canton de vaud.
4. Pour pouvoir déterminer une distance fictive de propagation du feu autour des forêts il nous faut utiliser l'outil *Tampon*. Comme couche source on met celle des forêts dans le canton de vaud (créee lors de l'étape présédente) avec une distance de 250 mètres. Cette distance a été prise pour que l'on puisse voir un certain impact sur les infrastructures si ces feux se produisaient. Si nous avions pris des distance comme 500 mètres ou même 1 km cela n'aurait pas eu tellement de sens car tout le canton de Vaud serait sous les flammes et l'utilité d'une carte thématique n'aurait servi à rien.
5. Pour déterminer quelles sont les infrastructures touchées par les feux on va utilisé l'outil *séléction par localisation*. Dans la fenêtre qui s'ouvre, on met par exemple dans *séléctionnez les entités depuis* la couche des bâtiments du canton de Vaud puis on clique sur *intersecte* et pour finir dans *En comparant les entités de* on met la zone tampon de 250m puis valider. Cette manipulation mettra les bâtiments touchés en surbrillance et pour en faire une couche on clique sur la couche principale des bâtiments du canton de vaud puis sur *exporter* puis *sauvegarder les entités séléctionnées sous..*.
