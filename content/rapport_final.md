# Rapport final
## Contexte et objectifs
L'été 2026 a connu de fortes vagues de chaleur et des périodes de sécheresse dans l'environnement, cela s'est vu surtout en France voisine où les surfaces de forêt ont subi beaucoup de perte de surface à cause des incendies qui se sont produits. J'ai choisi le canton de Vaud car c'est un canton où sa surface présente beaucoup de forêts.
Le but de ce travail de recherche est de démontrer via des cartes thématiques quels seraient les impacts si des feux de forêts se produisaient sur une distance hypothétique en Suisse et plus particulièrement dans le canton de Vaud. L'objectif recherché est de montrer combien de bâtiments seraient touchés et quelles communes subiraient le plus de dégâts.
### Question de recherche
- Quels seraient les zones (communes comme bâtiments) les plus touchées lors de feu de forêt dans le canton de Vaud. 
### Hypothèse de recherche
 - Certaines communes seront plus touchées que d'autres sur une distance de propagation des feux de 250 mètres. Le nombre de bâtiments touchés variera aussi suivants les zones.
### Modèle souhaité
- Pour la chaîne de prétraitement, celle-ci est faite avec le Modeleur graphique du logiciel QGIS 4.2
- J’ai choisi un modèle de classification pour ce travail afin qu'il soit plus représentatif et démonstartif sur une carte thématique et que sa lecture soit claire et compréhensible.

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
- Schéma de la chaîne de pré-traitement

![Modèle QGIS](img/Modèle_QGIS.png)

## Résultats

### Cartes du scénario

```{embed} #carte-districts
```

```{embed} #carte-communes
```

```{embed} #sensibilite-distance
```

### Régression spatialisée

(Texte d'explication : objectif, variables, modèle, choix des intervalles de prédiction…)

```{embed} #reg-modele
```

```{embed} #reg-evaluation
```

```{embed} #reg-ic-bootstrap
```

```{embed} #reg-ip-graphique
```

```{embed} #reg-cartes
```

### Incertitudes

```{embed} #incertitudes-tableau
```
### Résultats obtenus avec QGIS
![Carte bâtiments touchés](img/Carte_bat_touchés.png)
![Carte communes touchées](img/Carte_communes_touchées.png)

Ce qu'on peut dire sur les carte est qu'elles ne dépendent pas seulement des données : la même série de comptages donne des classes différentes selon l'outil, la méthode des quantiles et les entités incluses (ici, les morceaux de districts et communes voisins à zéro). Les comptages eux-mêmes restent approximatifs, car swissTLMRegio regroupe souvent plusieurs bâtiments en un seul polygone et la zone tampon fixe de 250 m ne représente pas la propagation réelle d'un feu.

- On peut constater que les résultats obtenus manuellement via le logiciel QGIS est ceux obtenu par modélisation sont plutôt similaire. les différences sont au niveau des couleurs qui ne sont pas exactement les mêmes et aussi au niveau des légendes qui sont plus complètes dans le résultat de la modélisation.
- De manière générale, les résultats obtenus via la méthode QGIS ou la modélisation réponde à la question de recherche et permet de visualiser combien de bâtiments seraient touché et quelles communes seraient les plus impactées par ces feux de forêts qui se propageraient sur 250 mètres
## Modèle souhaité
- Pour la chaîne de prétraitement, celle-ci est faite avec le Modeleur graphique du logiciel QGIS 4.2
- J’ai choisi un modèle de classification pour ce travail afin qu'il soit plus représentatif et démonstartif sur une carte thématique et que sa lecture soit claire et compréhensible.
