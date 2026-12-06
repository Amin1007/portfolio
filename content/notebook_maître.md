## Question de recherche
- Quels seraient les zones (communes comme bâtiments) les plus touchées lors de feu de forêt dans le canton de Vaud. 
- J’ai choisi cette question de recherche car cette année 2026 a beaucoup été marqué par des feux de forêts majoritairement en France mais aussi en Suisse donc je trouvais intéressant de montrer par un scénario fictif s’il devait y avoir des feux de forêt dans une région (en l’occurrence celle du canton de Vaud pour ce projet) pour voir quelles zones du canton seraient les plus touchées par ces feux. 
## Hypothèse de recherche
 - Certaines zones seront plus touchées que d'autres sur une certaine distance suivant la propagation du feux ainsi que divers bâtiments ou peut-être que non.
## Modèle souhaité
- Pour la chaîne de prétraitement, celle-ci est faite avec le Modeleur graphique du logiciel QGIS 4.2
- J’ai choisi un modèle de classification pour ce travail afin qu'il soit plus représentatif et démonstartif sur une carte thématique et que sa lecture soit claire et compréhensible. 
# Feux de forêt dans le canton de Vaud : Combien de bâtiment et quelles communes seraient les plus touchés ?

*Scénario fictif : zone tampon de 250 m autour des surfaces de forêt*

## Question de recherche

Quelles seraient les zones (communes comme bâtiments) les plus touchées lors de feux de forêt dans le canton de Vaud ?

Cette question a été choisie car l'année 2026 a beaucoup été marquée par des feux de forêt, majoritairement en France mais aussi en Suisse. Il était donc intéressant de montrer, par un scénario fictif, quelles zones du canton de Vaud seraient les plus touchées si de tels feux devaient s'y produire.

## Hypothèse de recherche

Certaines zones seront touchées sur une certaine distance, suivant la propagation du feu, ainsi que divers bâtiments (ou peut-être pas).

## Variables

| Type | Variable | Description |
|---|---|---|
| Sortie | `nb_bat_touches` | nombre de bâtiments touchés par la zone tampon, par district et par commune, représenté en degrés de couleur (classification par quantiles) |
| Entrée | cantons, communes, districts, forêt, bâtiments | couches vectorielles (polygones) |
| Habillage | lacs | uniquement pour la lecture des cartes |
| Paramètre du scénario | distance de propagation du feu | 250 m autour des surfaces de forêt |

**Pourquoi 250 m ?** Cette distance permet de voir un certain impact sur les infrastructures. Avec 500 m, voire 1 km, tout le canton de Vaud serait sous les flammes et une carte thématique n'aurait plus d'utilité (voir le test de sensibilité en section 7).

## Données

| Couche | Source | Lien de téléchargement | Licence | Date de téléchargement | Système de coordonnées | Résolution / précision | Rôle |
|---|---|---|---|---|---|---|---|
| Cantons | swissBOUNDARIES3D, swisstopo | [swissboundaries3d_2026-01_2056_5728.gpkg.zip](https://data.geo.admin.ch/ch.swisstopo.swissboundaries3d/swissboundaries3d_2026-01/swissboundaries3d_2026-01_2056_5728.gpkg.zip) | OGD swisstopo | 05.11.2026 | EPSG:2056 (CH1903+ / LV95) | vecteur (polygones) ; voir la fiche swisstopo | variable d'entrée |
| Communes | swissTLMRegio, swisstopo | [swisstlmregio_2026_2056.gpkg.zip](https://data.geo.admin.ch/ch.swisstopo.swisstlmregio/swisstlmregio_2026/swisstlmregio_2026_2056.gpkg.zip) | OGD swisstopo | 05.11.2026 | EPSG:2056 (CH1903+ / LV95) | vecteur (polygones) ; produit généralisé (usage ~1:200 000) | variable d'entrée |
| Districts | swissTLMRegio, swisstopo | idem | OGD swisstopo | 05.11.2026 | EPSG:2056 (CH1903+ / LV95) | idem | variable d'entrée |
| Bâtiments | swissTLMRegio, swisstopo | idem | OGD swisstopo | 05.11.2026 | EPSG:2056 (CH1903+ / LV95) | idem | variable d'entrée |
| Lacs | swissTLMRegio, swisstopo | idem | OGD swisstopo | 05.11.2026 | EPSG:2056 (CH1903+ / LV95) | idem | habillage de la carte |
| Surface de forêt | swissTLM3D, swisstopo | [swisstlm3d_2026-02_2056_5728.gpkg.zip](https://data.geo.admin.ch/ch.swisstopo.swisstlm3d/swisstlm3d_2026-02/swisstlm3d_2026-02_2056_5728.gpkg.zip) | OGD swisstopo | 05.11.2026 | EPSG:21781 (CH1903 / LV03), reprojetée en EPSG:2056 dans ce notebook | vecteur (polygones) ; précision planimétrique de l'ordre du mètre | variable d'entrée |

> Les colonnes « Licence » et « Résolution / précision » sont à confirmer d'après les fiches de métadonnées de swisstopo avant le rendu.

## Organisation du GeoPackage

Les données brutes restent dans le dossier `donnees/`. Le notebook crée le GeoPackage `projet.gpkg` :

| Préfixe des couches | Contenu | Section |
|---|---|---|
| `input_*` | couches prétraitées (canton, forêt, tampon, bâtiments, centroïdes, districts, communes, lacs) : équivalent de la chaîne du Modeleur graphique | 4 |
| `results_*` | couches de résultats : districts et communes avec le nombre de bâtiments touchés et leur classe | 8 |

Les cartes sont aussi exportées en PNG dans `figures/`.

## Reproduire le notebook

1. Installer les bibliothèques : `geopandas` (≥ 1.0), `shapely` (≥ 2.0), `pyogrio`, `matplotlib`, `numpy`, `pandas`, `requests`.
2. Placer les fichiers de données dans `donnees/` (le notebook les retrouve par leur nom, même dans des sous-dossiers) **ou** mettre `TELECHARGER = True` dans la section 1.
3. Exécuter *Restart & Run All*. Aucune étape n'est aléatoire ; la graine est tout de même fixée.
