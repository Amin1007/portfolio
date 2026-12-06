# Rapport final
## Contexte et objectifs
L'été 2026 a connu de fortes vagues de chaleur et des périodes de sécheresse dans l'environnement, cela s'est vu surtout en France voisine où les surfaces de forêt ont subi beaucoup de perte de surface à cause des incendies qui se sont produits. J'ai choisi le canton de Vaud car c'est un canton où sa surface présente beaucoup de forêts.
Le but de ce travail de recherche est de démontrer via des cartes thématiques quels seraient les impacts si des feux de forêts se produisaient sur une distance hypothétique en Suisse et plus particulièrement dans le canton de Vaud. L'objectif recherché est de montrer combien de bâtiments seraient touchés et quelles communes subiraient le plus de dégâts.
### Question de recherche
- Quels seraient les zones (communes comme bâtiments) les plus touchées lors de feu de forêt dans le canton de Vaud. 
### Hypothèse de recherche
 - Certaines communes seront plus touchées que d'autres sur une distance de propagation des des feux de 250 mètres. Le nombre de bâtiments touchés variera aussi suivants les zones.

## Méthodologie
### Géodonnées
Voici les données d'origine avec leur source et lien respectifs :
- Couche *Canton*, swissBOUNDARIES3D, swisstopo, vecteur (polygones), https://data.geo.admin.ch/ch.swisstopo.swissboundaries3d/swissboundaries3d_2026-01/swissboundaries3d_2026-01_2056_5728.gpkg.zip, 05.11.2026, EPSG:2056 - CH1903+ / LV95, variable d’entrée
- Cocuhe *Communes*, swissTLMRegio, swisstopo, vecteur (polygones), https://data.geo.admin.ch/ch.swisstopo.swisstlmregio/swisstlmregio_2026/swisstlmregio_2026_2056.gpkg.zip, 05.11.2026, EPSG:2056 - CH1903+ / LV95, variable d’entrée
- Couche *Surface de forêt*, swissTLM3D, swisstopo, vecteur (polygones), https://data.geo.admin.ch/ch.swisstopo.swisstlm3d/swisstlm3d_2026-02/swisstlm3d_2026-02_2056_5728.gpkg.zip, 05.11.2026, EPSG:21781 - CH1903 / LV03, variable d’entrée
- Couche *District*, swissTLMRegio, swisstopo, vecteur (polygones), https://data.geo.admin.ch/ch.swisstopo.swisstlmregio/swisstlmregio_2026/swisstlmregio_2026_2056.gpkg.zip, 05.11.2026, EPSG:2056 - CH1903+ / LV95, variable d’entrée
- Couche *Bâtiments*, swissTLMRegio, swisstopo, vecteur (polygones), https://data.geo.admin.ch/ch.swisstopo.swisstlmregio/swisstlmregio_2026/swisstlmregio_2026_2056.gpkg.zip, 05.11.2026, EPSG:2056 - CH1903+ / LV95, variable d’entrée
- Couche *Lacs*, swissTLMRegio, swisstopo, vecteur (polygones), https://data.geo.admin.ch/ch.swisstopo.swisstlmregio/swisstlmregio_2026/swisstlmregio_2026_2056.gpkg.zip, 05.11.2026, EPSG:2056 - CH1903+ / LV95, habillage de la carte

En ce qui concerne ces jeux de données celui qui m'as posé le plus de problème est celui de *swissTLM3D* car ils contient énormément de données allant par exemple des données hydrauliques en tout genre aux des surfaces de forêts. De plus celui si ne se limite pas aux frontières suisses, il prend aussi des données des pays limitrophes ce qui leur rend complexe. Pour les autres jeux de données ceux-ci se limitent aux frontières suisses ce qui les rendent faciles à exploiter.

### Chaîne de pré-traitement (S'il faut plus d'informations consulté le README)
- Pour commencer on utilise les données brutes des cantons en y appliquant une sélection par expression pour avoir uniquement le canton de Vaud puis on le regroupe pour que ça en fasse une couche.
- Ensuite on prend les données brutes des bâtiments, communes, districts, forêts et lacs pour les couper aux dimensions du canton de Vaud et avoir uniquement les données qui concernent ce canton.
Une fois toutes les données coupées on peut commencer à travailler sur la question de recherche en appliquant une zone tampon de 250 mètres sur les forêts du canton de Vaud et en appliquant une extraction par localisation afin de voir et quantifier les bâtiments qui sont touchés par cette zone tampon.
- Pour terminer on effectue les manipulations pour la mise en place de la création des futures cartes en appliquant un comptage des points (bâtiments) dans les polygones (communes et districts) afin de voir combien de bâtiments sont touchées dans les districts et quelles communes sont les plus touchées.
- Schéma de la chaîne de pré-traitement :

![Modèle QGIS](img/Modèle_QGIS.png)

## Résultats

## Modèle souhaité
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
## Etapes dans QGIS
1. On veut garder que le canton de Vaud de la couche des cantons. Pour ce faire on applique une *sélection par expression* dans l'onglet du même nom et on rentre : *"name" ILIKE 'Vaud'*.
2. Via l'expression précédente, le canton de Vaud est en surbrillance et avec on utlise l'outil *regrouper* comme couche d'entrée *canton*, on côche les entités sélectionnées et cela nous sort une couche uniquement avec le canton de Vaud.
3. Pour cette étape on va utiliser l'outil *couper* avec les couches : forêt, bâtiments, districts, communes et la couche des lacs pour l'habillage de la carte afin que toutes ces couches soient dimensionnées à celle du canton de Vaud. Exemple : comme couche source on met forêt et la couche de superposition celle du canton de vaud. Puis on répète cela pour chaque couche que l'on veut dimensionnée à la taille du canton de vaud.
4. Pour pouvoir déterminer une distance fictive de propagation du feu autour des forêts il nous faut utiliser l'outil *Tampon*. Comme couche source on met celle des forêts dans le canton de vaud (créee lors de l'étape présédente) avec une distance de 250 mètres. Cette distance a été prise pour que l'on puisse voir un certain impact sur les infrastructures si ces feux se produisaient. Si nous avions pris des distance comme 500 mètres ou même 1 km cela n'aurait pas eu tellement de sens car tout le canton de Vaud serait sous les flammes et l'utilité d'une carte thématique n'aurait servi à rien.
5. Pour déterminer quelles sont les infrastructures touchées par les feux on va utilisé l'outil *séléction par localisation*. Dans la fenêtre qui s'ouvre, on met par exemple dans *séléctionnez les entités depuis* la couche des bâtiments du canton de Vaud puis on clique sur *intersecte* et pour finir dans *En comparant les entités de* on met la zone tampon de 250m puis valider. Cette manipulation mettra les bâtiments touchés en surbrillance et pour en faire une couche on clique sur la couche principale des bâtiments du canton de vaud puis sur *exporter* puis *sauvegarder les entités séléctionnées sous..*.
## Etapes pour faire la carte des bâtimens touchés
- Dans cette étape nous allons créer une carte thématique avec des graduations de couleurs pour montrer combien de bâtiments seraient fictivement touchés lors de feux de forêt et dans quels districts du canton de vaud ils se trouvent.
- On reprend la couche obtenue à l'étape 5 précédente.
1. Dans un premier temps on va transformer les bâtiments en point cela évite qu'un bâtiment qui est à cheval entre deux districts soit compté deux fois. Pour ce faire, cherchez l'outil *centroïde* pour les convertir en point
2. Une fois les bâtiments convertis, on aimerait savoir combien il y en a qui sont touchés par districts. Pour cela cherchez l'outil *compter les points dans les polygones*. Comme couche polygone mettez *district_vaud* , celle des points *centroïdes* et dans le champ de comptage nommez-le *"nb_bat_touchés"*. Le résultat sera une copie de la couche *district_vaud* mais avec une colonne en plus dans sa table d'attributs avec le nombre de bâtiments touchés dans chaque districts.
3. Pour faire la graduation de couleurs, il faut aller dans la *symbologie* de la couche fraîchement obtenue, puis changer le type en *gradué* et comme valeurs prendre la colonne où se situe le nombre de bâtiments touchés donc *"nb_bat_touchés"*. Choisissez comme mode *Quantile* puis classer. Le résultat sera une carte avec des degrés de couleurs montrant les districts où leurs bâtiments sont les plus touchés.
4. Pour afficher les noms des districts sur la couche, allez dans les propriétés de celle-ci puis l'onglet *étiquette* et dans le menu qui indique *"pas d'étiquettes"* choisissez *étiquettes simples* puis dans le champ *valeur* prenez celle où leurs noms sont (regarder table d'attributs).
## Etapes pour faire la carte des communes touchés par les feux
- Dans cette étape nous allons une carte des communes qui sont touchées en fonction de leurs bâtiments respectifs. Dans l'idée nous allons faire la même chose que pour la création de la carte précédente.
1. On reprend le *centroïde* des bâtiments crée précédemment
2. Dans l'outil *compter les points dans les polygones* au lieu de prendre la couche des districts, ici nous prendrons celle des communes du canton vaud; Donc comme couche polygone mettez *communes_vaud*.
3. Pour le reste c'est la même chose que pour la carte précédente. (vous pouvez ajouter les noms mais ça risque fortement de donner un aspect trop "chargé" à la carte)
