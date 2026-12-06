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

## 1. Configuration
```
from pathlib import Path
import zipfile

import numpy as np
import pandas as pd
import geopandas as gpd
import pyogrio
import shapely
import matplotlib.pyplot as plt
import matplotlib.patheffects as pe
from matplotlib.patches import Patch

# Graine aléatoire (aucun tirage aléatoire dans ce projet, fixée par principe)
GRAINE = 42
rng = np.random.default_rng(GRAINE)

# Chemins relatifs au dossier du notebook
RACINE = Path.cwd()
DOSSIER_DONNEES = RACINE / "donnees"
DOSSIER_FIGURES = RACINE / "figures"
GPKG_SORTIE = RACINE / "projet.gpkg"
DOSSIER_DONNEES.mkdir(exist_ok=True)
DOSSIER_FIGURES.mkdir(exist_ok=True)

# Paramètres du scénario
CRS_PROJET = "EPSG:2056"      # CH1903+ / LV95 (mètres)
NOM_CANTON = "Vaud"
DISTANCE_TAMPON = 250         # mètres

# Téléchargement automatique des données (désactivé par défaut)
TELECHARGER = False
TELECHARGER_TLM3D = False     # fichier très volumineux ; inutile si tp3.gpkg (couche Foret) est dans donnees/

URLS = {
    "swissBOUNDARIES3D": "https://data.geo.admin.ch/ch.swisstopo.swissboundaries3d/swissboundaries3d_2026-01/swissboundaries3d_2026-01_2056_5728.gpkg.zip",
    "swissTLMRegio": "https://data.geo.admin.ch/ch.swisstopo.swisstlmregio/swisstlmregio_2026/swisstlmregio_2026_2056.gpkg.zip",
    "swissTLM3D": "https://data.geo.admin.ch/ch.swisstopo.swisstlm3d/swisstlm3d_2026-02/swisstlm3d_2026-02_2056_5728.gpkg.zip",
}

# Fichiers et couches utilisés (mêmes que dans le projet QGIS)
SOURCES = {
    "cantons":   {"fichier": "swissBOUNDARIES3D_1_5_LV95_LN02.gpkg", "couche": "tlm_kantonsgebiet"},
    "communes":  {"fichier": "swissTLMRegio_BOUNDARIES_LV95.gpkg",   "couche": "swisstlmregio_hoheitsgebiet"},
    "districts": {"fichier": "swissTLMRegio_BOUNDARIES_LV95.gpkg",   "couche": "swisstlmregio_bezirksgebiet"},
    "batiments": {"fichier": "swissTLMRegio_Product_LV95.gpkg",      "couche": "tlmregio_buildings_building"},
    "lacs":      {"fichier": "swissTLMRegio_Product_LV95.gpkg",      "couche": "tlmregio_hydrography_lake"},
    "foret":     {"fichier": "tp3.gpkg",                             "couche": "Foret"},
}

# Couleurs des cartes (reprises de la symbologie du projet QGIS)
COULEURS_DISTRICTS = ["#f7eaea", "#f05b5b", "#b90202"]              # 3 classes
COULEURS_COMMUNES = ["#ffbfbf", "#ff8080", "#f50d0d", "#650e0e"]    # 4 classes
COULEUR_LACS = "#4079da"
COULEUR_CONTOUR = "#232323"
```
def telecharger_et_extraire(url, dossier):
    """Télécharge un fichier .zip (s'il n'est pas déjà présent) et l'extrait dans `dossier`."""
    import requests
    fichier_zip = dossier / url.split("/")[-1]
    if not fichier_zip.exists():
        print("Téléchargement :", url)
        with requests.get(url, stream=True, timeout=120) as r:
            r.raise_for_status()
            with open(fichier_zip, "wb") as f:
                for bloc in r.iter_content(chunk_size=1 << 20):
                    f.write(bloc)
    with zipfile.ZipFile(fichier_zip) as z:
        z.extractall(dossier)


if TELECHARGER:
    telecharger_et_extraire(URLS["swissBOUNDARIES3D"], DOSSIER_DONNEES)
    telecharger_et_extraire(URLS["swissTLMRegio"], DOSSIER_DONNEES)
if TELECHARGER_TLM3D:
    telecharger_et_extraire(URLS["swissTLM3D"], DOSSIER_DONNEES)


def trouver_fichier(nom):
    """Cherche un fichier par son nom dans `donnees/` (sous-dossiers compris)."""
    trouves = [p for p in DOSSIER_DONNEES.rglob("*") if p.is_file() and p.name.lower() == nom.lower()]
    if not trouves:
        raise FileNotFoundError(
            f"Fichier introuvable : {nom}. Placez-le dans '{DOSSIER_DONNEES}' ou mettez TELECHARGER = True."
        )
    return trouves[0]

## 2. Données sources

On charge les couches sources. Pour ne pas lire toute la Suisse, les couches sont lues uniquement dans le rectangle englobant du canton de Vaud (`bbox`). Elles sont ensuite :

- converties en 2D (certaines couches swisstopo contiennent une altitude Z) ;
- reprojetées en EPSG:2056 si nécessaire (la forêt peut être en EPSG:21781) ;
- réparées si une géométrie est invalide.
```
def _polygones_seulement(geoms):
    """Ne garde que les parties polygonales (une réparation ou une intersection peut créer d'autres types)."""
    geoms = np.asarray(geoms, dtype=object).copy()
    types = shapely.get_type_id(geoms)
    autres = ~np.isin(types, [3, 6])  # 3 = Polygon, 6 = MultiPolygon
    for i in np.where(autres)[0]:
        g = geoms[i]
        parties = [p for p in getattr(g, "geoms", []) if p.geom_type in ("Polygon", "MultiPolygon")]
        geoms[i] = shapely.union_all(parties) if parties else shapely.Polygon()
    return geoms


def remplacer_geometrie(gdf, geoms):
    sortie = gdf.copy()
    sortie[sortie.geometry.name] = gpd.GeoSeries(geoms, index=sortie.index, crs=gdf.crs)
    return sortie


def nettoyer(gdf):
    """2D, EPSG:2056, géométries valides, polygonales et non vides."""
    if gdf.crs is None:
        gdf = gdf.set_crs(CRS_PROJET)
    elif gdf.crs.to_epsg() != 2056:
        gdf = gdf.to_crs(CRS_PROJET)
    geoms = shapely.force_2d(np.asarray(gdf.geometry.values, dtype=object))
    geoms = _polygones_seulement(shapely.make_valid(geoms))
    gdf = remplacer_geometrie(gdf, geoms)
    return gdf[~gdf.geometry.is_empty].copy()


def lire(cle, bbox=None):
    """Lit une couche source (optionnellement dans une emprise donnée en EPSG:2056)."""
    fichier = trouver_fichier(SOURCES[cle]["fichier"])
    couche = SOURCES[cle]["couche"]
    if bbox is not None:
        crs_couche = pyogrio.read_info(fichier, layer=couche)["crs"]
        if crs_couche:  # l'emprise doit être exprimée dans le CRS de la couche
            bbox = tuple(gpd.GeoSeries([shapely.box(*bbox)], crs=CRS_PROJET).to_crs(crs_couche).total_bounds)
    return gpd.read_file(fichier, layer=couche, bbox=bbox)


# Cantons : on repère Vaud (équivalent de l'expression  "name" ILIKE 'Vaud')
cantons = lire("cantons")
canton_brut = nettoyer(cantons[cantons["name"].str.casefold() == NOM_CANTON.casefold()])
assert len(canton_brut) > 0, f"Canton '{NOM_CANTON}' introuvable dans la couche des cantons"
BBOX_VAUD = tuple(canton_brut.total_bounds)
print("Emprise du canton de Vaud (EPSG:2056) :", [round(v) for v in BBOX_VAUD])
```
```
def lire_foret(bbox):
    """Forêt : couche 'Foret' de tp3.gpkg ; à défaut, repli sur swissTLM3D (à vérifier)."""
    try:
        return lire("foret", bbox)
    except FileNotFoundError:
        print("tp3.gpkg introuvable : repli sur la couche de couverture du sol de swissTLM3D.")
        candidats = [p for p in DOSSIER_DONNEES.rglob("*.gpkg") if p.is_file() and p.name.lower().startswith("swisstlm3d")]
        if not candidats:
            raise
        # NB : noms de couche et de valeurs (objektart) à vérifier selon la version de swissTLM3D
        gdf = gpd.read_file(candidats[0], layer="tlm_bb_bodenbedeckung", bbox=bbox)
        gdf = gdf[gdf["objektart"].isin(["Wald", "Wald_offen"])]
        assert len(gdf) > 0, "Aucune surface de forêt trouvée : vérifier le filtre sur 'objektart'."
        return gdf


src = {
    "communes": nettoyer(lire("communes", BBOX_VAUD)),
    "districts": nettoyer(lire("districts", BBOX_VAUD)),
    "batiments": nettoyer(lire("batiments", BBOX_VAUD)),
    "lacs": nettoyer(lire("lacs", BBOX_VAUD)),
    "foret": nettoyer(lire_foret(BBOX_VAUD)),
}
print({nom: len(g) for nom, g in src.items()})
```
## 3. Analyse exploratoire

On regarde les couches sources dans l'emprise du canton, **avant** le découpage : certaines débordent sur les cantons voisins, ce qui justifie l'étape de découpage de la section 4. Les corrélations ne peuvent être examinées qu'une fois le tableau d'analyse construit : elles sont traitées en section 6.
```
resume = pd.DataFrame({
    nom: {
        "entités": len(g),
        "géométrie": ", ".join(sorted(g.geom_type.unique())),
        "surface totale (km²)": round(g.area.sum() / 1e6, 1),
    }
    for nom, g in src.items()
}).T
resume
```
```
fig, ax = plt.subplots(figsize=(11, 8))
src["districts"].plot(ax=ax, color="#eef3cd", edgecolor="#999999", linewidth=0.4)
src["foret"].plot(ax=ax, color="#5fbf5f", linewidth=0, rasterized=True)
src["batiments"].plot(ax=ax, color="#222222", linewidth=0, rasterized=True)
src["lacs"].plot(ax=ax, color=COULEUR_LACS, linewidth=0)
canton_brut.boundary.plot(ax=ax, color="red", linewidth=1.5)
ax.legend(
    handles=[
        Patch(facecolor="#5fbf5f", label="Forêt"),
        Patch(facecolor="#222222", label="Bâtiments"),
        Patch(facecolor=COULEUR_LACS, label="Lacs"),
        Patch(facecolor="none", edgecolor="red", label="Limite du canton de Vaud"),
    ],
    loc="lower right",
)
ax.set_title("Couches sources dans l'emprise du canton de Vaud (avant découpage)")
ax.set_axis_off()
plt.show()
```
```
fig, axes = plt.subplots(1, 2, figsize=(12, 4))
for ax, (cle, titre) in zip(axes, [("batiments", "Surface des bâtiments"), ("foret", "Surface des polygones de forêt")]):
    surfaces = src[cle].area
    surfaces = surfaces[surfaces > 0]
    ax.hist(np.log10(surfaces), bins=50, color="#888888", edgecolor="white")
    ax.set_xlabel("log10(surface en m²)")
    ax.set_ylabel("Nombre d'entités")
    ax.set_title(titre)
plt.tight_layout()
plt.show()
```
## 4. Chaîne de prétraitements

La chaîne du Modeleur graphique de QGIS (`Modèle_projet_perso.model3`) est reproduite ici en Python, étape par étape :

| Étape du modèle | Algorithme QGIS | Équivalent Python |
|---|---|---|
| Extraire par expression `"name" ILIKE 'Vaud'` | `native:extractbyexpression` | filtre sur le nom (section 2) |
| Regrouper | `native:dissolve` | `dissolve()` |
| Couper (forêt, bâtiments, districts, communes, lacs) | `native:clip` ×5 | fonction `decouper()` |
| Tampon de 250 m (sans regroupement, 5 segments, extrémités et jointures arrondies) | `native:buffer` | `shapely.buffer(..., 250, quad_segs=5)` |
| Extraire par localisation (*intersecte*) | `native:extractbylocation` | `sindex.query(..., predicate="intersects")` |
| Centroïdes | `native:centroids` | `.centroid` |
| Compter les points dans les polygones (districts, puis communes) | `native:countpointsinpolygon` ×2 | fonction `compter_points()` |

Les bâtiments sont transformés en centroïdes pour qu'un bâtiment à cheval sur deux districts (ou deux communes) ne soit pas compté deux fois.
```
def decouper(gdf, masque):
    """Équivalent de `native:clip` : tronque les entités de `gdf` à la limite du polygone `masque`."""
    shapely.prepare(masque)
    idx = np.sort(gdf.sindex.query(masque, predicate="intersects"))
    sub = gdf.iloc[idx]
    geoms = np.asarray(sub.geometry.values, dtype=object).copy()
    dedans = shapely.contains(masque, geoms)          # entités entièrement dans le canton : conservées telles quelles
    if (~dedans).any():
        geoms[~dedans] = shapely.intersection(geoms[~dedans], masque)
    sub = remplacer_geometrie(sub, _polygones_seulement(geoms))
    return sub[~sub.geometry.is_empty].copy()


def tamponner(gdf, distance):
    """Équivalent de `native:buffer` (sans regroupement, 5 segments par quart de cercle, extrémités et jointures arrondies)."""
    geoms = shapely.buffer(np.asarray(gdf.geometry.values, dtype=object), distance, quad_segs=5, cap_style="round", join_style="round")
    return gpd.GeoSeries(geoms, index=gdf.index, crs=gdf.crs)


def compter_points(polygones, points):
    """Équivalent de `native:countpointsinpolygon` : nombre de points situés dans chaque polygone."""
    polygones = polygones.reset_index(drop=True)
    paires = polygones.sindex.query(points.geometry.values, predicate="within")  # [indices points, indices polygones]
    return np.bincount(paires[1], minlength=len(polygones))
```
```
def espace(n):
    """Sépare les milliers par une espace : 12345 -> '12 345'."""
    return f"{int(n):,}".replace(",", " ")


# Étape 2 : regrouper les entités du canton de Vaud en une seule géométrie
canton_vd = canton_brut.dissolve()
masque = canton_vd.geometry.iloc[0]

# Étape 3 : couper toutes les couches à la limite du canton
foret_vd = decouper(src["foret"], masque)
batiments_vd = decouper(src["batiments"], masque)
districts_vd = decouper(src["districts"], masque)
communes_vd = decouper(src["communes"], masque)
lacs_vd = decouper(src["lacs"], masque)

# Étape 4 : zone tampon de 250 m autour des forêts (une géométrie par entité, sans regroupement)
tampon = gpd.GeoDataFrame(geometry=tamponner(foret_vd, DISTANCE_TAMPON), crs=CRS_PROJET)

# Étape 5 : bâtiments touchés = bâtiments qui intersectent la zone tampon
paires = tampon.sindex.query(batiments_vd.geometry.values, predicate="intersects")
batiments_touches = batiments_vd.iloc[np.unique(paires[0])].copy()

# Étape 6 : centroïdes des bâtiments touchés
centroides = batiments_touches.set_geometry(batiments_touches.geometry.centroid)

# Étapes 7 et 8 : nombre de bâtiments touchés par district et par commune
districts_res = districts_vd.reset_index(drop=True)
districts_res["nb_bat_touches"] = compter_points(districts_res, centroides)
communes_res = communes_vd.reset_index(drop=True)
communes_res["nb_bat_touches"] = compter_points(communes_res, centroides)

print(f"Bâtiments dans le canton : {espace(len(batiments_vd))}")
print(f"Bâtiments touchés        : {espace(len(batiments_touches))}")
print(f"Part touchée             : {len(batiments_touches) / len(batiments_vd):.1%}")
```
## 5. Modélisation : classification en degrés de couleur

Ce projet ne repose pas sur un modèle prédictif mais sur un **modèle de classification** : le nombre de bâtiments touchés est réparti en classes de même effectif (**quantiles**) afin que la carte thématique soit claire et lisible.

- districts : 3 classes ;
- communes : 4 classes.

Une valeur égale à une borne est rangée dans la classe inférieure, comme dans QGIS. Les bornes obtenues sont comparées à celles du projet QGIS ; l'option `UTILISER_BORNES_QGIS = True` permet de reprendre exactement les bornes du projet QGIS.
```
UTILISER_BORNES_QGIS = False
BORNES_QGIS = {                       # lues dans le projet QGIS (couches du groupe « results »)
    "districts": [0, 2.4, 369.4, 984],
    "communes": [0, 2, 8, 16, 170],
}


def bornes_quantiles(valeurs, k):
    """Bornes de k classes de même effectif (interpolation linéaire, comme QGIS)."""
    return np.quantile(np.asarray(valeurs, dtype=float), np.linspace(0, 1, k + 1))


def classer(valeurs, bornes):
    """Indice de classe de chaque valeur ; une valeur égale à une borne va dans la classe inférieure."""
    return np.digitize(np.asarray(valeurs, dtype=float), bornes[1:-1], right=True)


def fmt(x):
    return f"{int(round(x))}" if abs(x - round(x)) < 1e-9 else f"{x:.1f}".replace(".", ",")


if UTILISER_BORNES_QGIS:
    bornes_districts = np.array(BORNES_QGIS["districts"], dtype=float)
    bornes_communes = np.array(BORNES_QGIS["communes"], dtype=float)
else:
    bornes_districts = bornes_quantiles(districts_res["nb_bat_touches"], len(COULEURS_DISTRICTS))
    bornes_communes = bornes_quantiles(communes_res["nb_bat_touches"], len(COULEURS_COMMUNES))

districts_res["classe"] = classer(districts_res["nb_bat_touches"], bornes_districts)
communes_res["classe"] = classer(communes_res["nb_bat_touches"], bornes_communes)

tableau_classes = pd.DataFrame({
    "Carte": ["Districts"] * len(COULEURS_DISTRICTS) + ["Communes"] * len(COULEURS_COMMUNES),
    "Classe": list(range(1, len(COULEURS_DISTRICTS) + 1)) + list(range(1, len(COULEURS_COMMUNES) + 1)),
    "Borne inférieure": list(bornes_districts[:-1]) + list(bornes_communes[:-1]),
    "Borne supérieure": list(bornes_districts[1:]) + list(bornes_communes[1:]),
    "Entités": list(np.bincount(districts_res["classe"], minlength=len(COULEURS_DISTRICTS)))
               + list(np.bincount(communes_res["classe"], minlength=len(COULEURS_COMMUNES))),
})
print("Bornes dans le projet QGIS :", BORNES_QGIS)
tableau_classes
```
## 6. Résidus et contrôles

Il n'y a pas de modèle ajusté, donc pas de résidus au sens strict. Cette section remplit le même rôle de vérification :

1. **contrôles de cohérence** du comptage ;
2. **écart à une répartition proportionnelle** : un district très construit contient mécaniquement plus de bâtiments touchés. On compare donc le nombre observé de bâtiments touchés au nombre attendu si chaque bâtiment du canton avait la même probabilité d'être touché (taux global). Un écart positif signifie qu'il y a plus de bâtiments touchés qu'attendu.
```
# 1. Contrôles de cohérence
hors_districts = len(centroides) - districts_res["nb_bat_touches"].sum()
hors_communes = len(centroides) - communes_res["nb_bat_touches"].sum()
print(f"Centroïdes en dehors de tout district : {hors_districts}")
print(f"Centroïdes en dehors de toute commune : {hors_communes}")
print("(une valeur négative signifie qu'un centroïde tombe dans deux polygones qui se chevauchent)")
assert districts_res["nb_bat_touches"].max() <= len(centroides)
```
```
# 2. Écart à une répartition proportionnelle
centroides_tous = batiments_vd.set_geometry(batiments_vd.geometry.centroid)
districts_res["nb_bat_total"] = compter_points(districts_res, centroides_tous)
communes_res["nb_bat_total"] = compter_points(communes_res, centroides_tous)

taux_global = len(batiments_touches) / len(batiments_vd)
for tab in (districts_res, communes_res):
    tab["part_touchee_pct"] = np.where(tab["nb_bat_total"] > 0, 100 * tab["nb_bat_touches"] / tab["nb_bat_total"].where(tab["nb_bat_total"] > 0), np.nan)
    tab["nb_attendu"] = tab["nb_bat_total"] * taux_global
    tab["residu"] = tab["nb_bat_touches"] - tab["nb_attendu"]

colonnes = ["name", "nb_bat_total", "nb_bat_touches", "part_touchee_pct", "nb_attendu", "residu"]
districts_res[colonnes].sort_values("residu", ascending=False).round(1).reset_index(drop=True)
```
```
fig, axes = plt.subplots(1, 2, figsize=(12, 5))
for ax, tab, titre in zip(axes, (districts_res, communes_res), ("Districts", "Communes")):
    ax.scatter(tab["nb_bat_total"], tab["nb_bat_touches"], s=20, color="#b90202", alpha=0.7)
    xmax = tab["nb_bat_total"].max()
    ax.plot([0, xmax], [0, xmax * taux_global], color="#555555", linestyle="--", label=f"répartition proportionnelle ({taux_global:.0%})")
    r = np.corrcoef(tab["nb_bat_total"], tab["nb_bat_touches"])[0, 1]
    ax.set_title(f"{titre} (corrélation de Pearson r = {r:.2f})")
    ax.set_xlabel("Nombre total de bâtiments")
    ax.set_ylabel("Nombre de bâtiments touchés")
    ax.legend()
plt.tight_layout()
plt.show()
```
## 7. Cartes du scénario et incertitudes

Les deux cartes thématiques correspondent aux couches du groupe `results` du projet QGIS :

- **carte des districts** : degrés de couleur selon le nombre de bâtiments touchés, avec le nom des districts ;
- **carte des communes** : même principe (sans noms, pour ne pas surcharger la carte).

Les lacs servent d'habillage.
```
def barre_echelle(ax, emprise, longueur_m=10_000):
    """Barre d'échelle placée dans le coin inférieur gauche de l'emprise du canton."""
    xmin, ymin, xmax, ymax = emprise
    x = xmin + 0.02 * (xmax - xmin)
    y = ymin + 0.04 * (ymax - ymin)
    ax.plot([x, x + longueur_m], [y, y], color="black", linewidth=3, solid_capstyle="butt", zorder=10)
    ax.text(x + longueur_m / 2, y + 0.012 * (ymax - ymin), f"{longueur_m // 1000} km", ha="center", va="bottom", fontsize=8, zorder=10)


def carte_gradue(gdf, champ, bornes, couleurs, titre, fichier, entite, etiquettes=None):
    fig, ax = plt.subplots(figsize=(11, 8))
    classes = classer(gdf[champ], bornes)
    gdf.plot(ax=ax, color=[couleurs[i] for i in classes], edgecolor=COULEUR_CONTOUR, linewidth=0.5, zorder=1)
    lacs_vd.plot(ax=ax, color=COULEUR_LACS, edgecolor=COULEUR_CONTOUR, linewidth=0.3, zorder=2)
    canton_vd.boundary.plot(ax=ax, color=COULEUR_CONTOUR, linewidth=1.2, zorder=3)

    if etiquettes:
        for _, ligne in gdf.iterrows():
            pt = ligne.geometry.representative_point()
            ax.annotate(
                ligne[etiquettes], (pt.x, pt.y), ha="center", va="center", fontsize=8, fontweight="bold",
                color="#323232", path_effects=[pe.withStroke(linewidth=2.5, foreground="white")], zorder=5,
            )

    effectifs = np.bincount(classes, minlength=len(couleurs))
    handles = [
        Patch(facecolor=couleurs[i], edgecolor=COULEUR_CONTOUR,
              label=f"{fmt(bornes[i])} – {fmt(bornes[i + 1])}  ({effectifs[i]} {entite if effectifs[i] > 1 else entite.rstrip('s')})")
        for i in range(len(couleurs))
    ]
    handles.append(Patch(facecolor=COULEUR_LACS, edgecolor=COULEUR_CONTOUR, label="Lacs"))
    ax.legend(handles=handles, title="Bâtiments touchés", loc="upper left", bbox_to_anchor=(1.02, 0.85),
              frameon=True, fontsize=9, title_fontsize=10)

    ax.set_aspect("equal")
    ax.set_axis_off()
    ax.set_title(titre, fontsize=13, fontweight="bold")
    barre_echelle(ax, canton_vd.total_bounds)
    ax.annotate("N", xy=(1.06, 1.0), xytext=(1.06, 0.92), xycoords="axes fraction", ha="center",
                fontsize=13, fontweight="bold", arrowprops=dict(arrowstyle="-|>", color="black", lw=1.5))
    fig.text(0.5, 0.06, f"Scénario fictif : zone tampon de {DISTANCE_TAMPON} m autour des surfaces de forêt. "
             "Source : swisstopo (swissBOUNDARIES3D, swissTLMRegio, swissTLM3D).", ha="center", fontsize=8, color="#555555")
    fig.savefig(DOSSIER_FIGURES / fichier, dpi=200, bbox_inches="tight")
    return fig


fig_districts = carte_gradue(
    districts_res, "nb_bat_touches", bornes_districts, COULEURS_DISTRICTS,
    "Bâtiments touchés par un feu de forêt fictif, par district (canton de Vaud)",
    "carte_districts_batiments_touches.png", "districts", etiquettes="name",
)
plt.show()
```
```
fig_communes = carte_gradue(
    communes_res, "nb_bat_touches", bornes_communes, COULEURS_COMMUNES,
    "Bâtiments touchés par un feu de forêt fictif, par commune (canton de Vaud)",
    "carte_communes_batiments_touches.png", "communes",
)
plt.show()
```
### Sensibilité à la distance de propagation

La distance de 250 m est un choix. On regarde comment la part de bâtiments touchés évolue avec d'autres distances, ce qui justifie (ou non) le choix de 250 m.
```
distances = [100, 250, 500, 1000]
lignes = []
for d in distances:
    t = tamponner(foret_vd, d)
    p = t.sindex.query(batiments_vd.geometry.values, predicate="intersects")
    n = np.unique(p[0]).size
    lignes.append({"Distance (m)": d, "Bâtiments touchés": n, "Part des bâtiments du canton (%)": round(100 * n / len(batiments_vd), 1)})
pd.DataFrame(lignes)
```
## 8. Export

Les couches sont écrites dans `projet.gpkg` : préfixe `input_` pour les couches prétraitées, préfixe `results_` pour les résultats. Les noms de champs sont sans accents pour faciliter la réutilisation.
```
couches_input = {
    "input_canton_vaud": canton_vd[["geometry"]],
    "input_foret_vaud": foret_vd[["geometry"]],
    "input_tampon_foret": tampon,
    "input_batiments_vaud": batiments_vd[["geometry"]],
    "input_batiments_touches": batiments_touches[["geometry"]],
    "input_centroides_touches": centroides[["geometry"]],
    "input_districts_vaud": districts_vd,
    "input_communes_vaud": communes_vd,
    "input_lacs_vaud": lacs_vd,
}
couches_results = {
    "results_districts_nb_bat_touches": districts_res,
    "results_communes_nb_bat_touches": communes_res,
}

if GPKG_SORTIE.exists():
    GPKG_SORTIE.unlink()   # on repart d'un fichier propre pour que l'exécution soit reproductible
for nom, gdf in {**couches_input, **couches_results}.items():
    gdf.to_file(GPKG_SORTIE, layer=nom, driver="GPKG")

print(pyogrio.list_layers(GPKG_SORTIE))
```
## 9. Conclusion
```
top_d = districts_res.sort_values("nb_bat_touches", ascending=False).head(3)
top_c = communes_res.sort_values("nb_bat_touches", ascending=False).head(3)

print(f"Avec une zone tampon de {DISTANCE_TAMPON} m autour des forêts, {espace(len(batiments_touches))} bâtiments sur "
      f"{espace(len(batiments_vd))} ({taux_global:.1%}) seraient touchés dans le canton de Vaud.")
print("\nDistricts comptant le plus de bâtiments touchés :")
for _, r in top_d.iterrows():
    print(f"  - {r['name']} : {int(r['nb_bat_touches'])} bâtiments ({r['part_touchee_pct']:.1f} % de ses bâtiments)")
print("\nCommunes comptant le plus de bâtiments touchés :")
for _, r in top_c.iterrows():
    print(f"  - {r['name']} : {int(r['nb_bat_touches'])} bâtiments ({r['part_touchee_pct']:.1f} % de ses bâtiments)")
```
### Réponse à la question de recherche

Les zones les plus touchées sont celles qui apparaissent dans les classes les plus foncées des deux cartes (section 7), et dont les noms sont listés ci-dessus. Le tableau de la section 6 permet de distinguer deux cas : les districts et communes où le nombre de bâtiments touchés est élevé simplement parce qu'ils comptent beaucoup de bâtiments, et ceux où la part de bâtiments touchés est supérieure à la moyenne du canton (résidu positif). L'hypothèse de départ (des zones touchées sur une certaine distance, avec divers bâtiments) est confirmée si la zone tampon atteint effectivement des bâtiments, ce que le décompte ci-dessus permet de vérifier.

### Limites

- **Scénario fictif** : la zone tampon est une distance constante de 250 m autour de toutes les forêts. Elle ne modélise ni la propagation réelle (vent, pente, végétation, météo), ni l'intervention des secours, ni la probabilité qu'un feu se déclare.
- **Choix de la distance** : le résultat dépend fortement de ce paramètre (voir le test de sensibilité en section 7). Si une distance plus petites avait été prises comme par exemple 100 mètres peu de bâtiments auraient été pris en compte et si celle-ci avait été trop grande comme 500 mètres alors tout le canton serait sous les flammes et l'intérêt d'une carte thématique ne servirait plus à rien.
- **Bâtiments** : swissTLMRegio est un produit généralisé (usage ~1:200 000) ; le nombre de bâtiments peut différer de celui des données cadastrales ou de swissTLM3D.
- **Centroïdes** : un bâtiment est assigné à un seul district ou une seule commune d'après son centroïde, ce qui peut déplacer légèrement le comptage pour les bâtiments proches d'une limite.
- **Nombre brut** : la carte montre un nombre absolu, influencé par la densité du bâti et la taille des districts ou communes ; la section 6 donne la part et l'écart à une répartition proportionnelle pour nuancer la lecture.
- **Classification** : les classes par quantiles contiennent le même nombre d'entités et dépendent donc de la distribution observée ; elles ne sont pas comparables telles quelles avec un autre scénario.
