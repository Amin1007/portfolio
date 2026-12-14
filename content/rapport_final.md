# Rapport final
## Contexte et objectifs
L'été 2026 a connu de fortes vagues de chaleur et des périodes de sécheresse dans l'environnement, cela s'est vu surtout en France voisine où les surfaces de forêt ont subi beaucoup de perte de surface à cause des incendies qui se sont produits. J'ai choisi le canton de Vaud car c'est un canton où sa surface présente beaucoup de forêts.
Le but de ce travail de recherche est de démontrer via des cartes thématiques quels seraient les impacts si des feux de forêts se produisaient sur une distance hypothétique en Suisse et plus particulièrement dans le canton de Vaud. L'objectif recherché est de montrer combien de bâtiments seraient touchés et quelles communes subiraient le plus de dégâts.
### Question de recherche
- Quels seraient les zones (communes comme bâtiments) les plus touchées lors de feu de forêt dans le canton de Vaud. 
### Hypothèse de recherche
 - Certaines communes seront plus touchées que d'autres sur une distance de propagation des feux de 250 mètres. Le nombre de bâtiments touchés variera aussi suivants les zones.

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
### Régression spatialisée
### Incertitudes
   "## 7.3 Incertitudes quantifiées\n",
    "\n",
    "On distingue trois types d'incertitude, chacun chiffré avec son unité :\n",
    "\n",
    "- **Mesure** (qualité des données d'entrée) :\n",
    "  - *Position des bâtiments.* swissTLMRegio est généralisé pour une échelle de base de 1:200 000, et swisstopo n'y donne pas de précision planimétrique chiffrée. On prend comme ordre de grandeur la précision graphique usuelle de 0,2 mm à l'échelle de la carte, soit **±40 m** au sol, et on recalcule le scénario avec des zones tampons de 210 m et 290 m.\n",
    "  - *Bâtiments regroupés.* Dans swissTLMRegio, un polygone représente souvent un **groupe de bâtiments**. Les comptages sont donc des nombres d'objets, pas de bâtiments réels (incertitude non chiffrable ici).\n",
    "  - *Bâtiments à cheval sur une limite.* On compte les bâtiments touchés qui chevauchent une limite communale : leur attribution par le centroïde est arbitraire.\n",
    "- **Estimation** (modèle) : IC 95 % de l'effet du boisement (analytique et bootstrap), RMSE de validation avec son IC bootstrap, et demi-largeur de l'intervalle de prédiction.\n",
    "- **Visualisation** (passage des valeurs aux classes de couleur) : part des communes qui changent de classe si la distance varie de ±40 m (bornes fixées), part des communes classées différemment avec les bornes de QGIS, et amplitude de la classe la plus large (deux communes de cette classe ont la même couleur malgré un tel écart)."
   ]
  },
  {
   "cell_type": "code",
   "execution_count": 25,
   "id": "9d3a9e75",
   "metadata": {},
   "outputs": [
    {
     "data": {
      "text/html": [
       "<div>\n",
       "<style scoped>\n",
       "    .dataframe tbody tr th:only-of-type {\n",
       "        vertical-align: middle;\n",
       "    }\n",
       "\n",
       "    .dataframe tbody tr th {\n",
       "        vertical-align: top;\n",
       "    }\n",
       "\n",
       "    .dataframe thead th {\n",
       "        text-align: right;\n",
       "    }\n",
       "</style>\n",
       "<table border=\"1\" class=\"dataframe\">\n",
       "  <thead>\n",
       "    <tr style=\"text-align: right;\">\n",
       "      <th></th>\n",
       "      <th>Type</th>\n",
       "      <th>Source d'incertitude</th>\n",
       "      <th>Valeur</th>\n",
       "      <th>Unité</th>\n",
       "    </tr>\n",
       "  </thead>\n",
       "  <tbody>\n",
       "    <tr>\n",
       "      <th>0</th>\n",
       "      <td>Mesure</td>\n",
       "      <td>Position des bâtiments (±40 m → tampon 210–290 m)</td>\n",
       "      <td>4 012 – 5 136 (réf. 4 596)</td>\n",
       "      <td>bâtiments</td>\n",
       "    </tr>\n",
       "    <tr>\n",
       "      <th>1</th>\n",
       "      <td>Mesure</td>\n",
       "      <td>Idem, en part du canton</td>\n",
       "      <td>29.7 – 38.0 (réf. 34.0)</td>\n",
       "      <td>%</td>\n",
       "    </tr>\n",
       "    <tr>\n",
       "      <th>2</th>\n",
       "      <td>Mesure</td>\n",
       "      <td>Bâtiments touchés à cheval sur une limite communale</td>\n",
       "      <td>121 (2.6 % des touchés)</td>\n",
       "      <td>bâtiments</td>\n",
       "    </tr>\n",
       "    <tr>\n",
       "      <th>3</th>\n",
       "      <td>Estimation</td>\n",
       "      <td>Effet du boisement, IC 95 % analytique</td>\n",
       "      <td>0.80 [0.62 ; 0.98]</td>\n",
       "      <td>pp / point de %</td>\n",
       "    </tr>\n",
       "    <tr>\n",
       "      <th>4</th>\n",
       "      <td>Estimation</td>\n",
       "      <td>Effet du boisement, IC 95 % bootstrap (blocs)</td>\n",
       "      <td>0.80 [0.63 ; 1.07]</td>\n",
       "      <td>pp / point de %</td>\n",
       "    </tr>\n",
       "    <tr>\n",
       "      <th>5</th>\n",
       "      <td>Estimation</td>\n",
       "      <td>RMSE de validation (IC 95 % bootstrap)</td>\n",
       "      <td>23.0 [20.7 ; 24.2]</td>\n",
       "      <td>pp</td>\n",
       "    </tr>\n",
       "    <tr>\n",
       "      <th>6</th>\n",
       "      <td>Estimation</td>\n",
       "      <td>Demi-largeur de l'intervalle de prédiction conforme à 90 %</td>\n",
       "      <td>±38.4</td>\n",
       "      <td>pp</td>\n",
       "    </tr>\n",
       "    <tr>\n",
       "      <th>7</th>\n",
       "      <td>Estimation</td>\n",
       "      <td>Couverture réelle de l'IP analytique à 90 %</td>\n",
       "      <td>89</td>\n",
       "      <td>%</td>\n",
       "    </tr>\n",
       "    <tr>\n",
       "      <th>8</th>\n",
       "      <td>Visualisation</td>\n",
       "      <td>Communes changeant de classe avec un tampon de 210 ou 290 m</td>\n",
       "      <td>26.2</td>\n",
       "      <td>% des communes</td>\n",
       "    </tr>\n",
       "    <tr>\n",
       "      <th>9</th>\n",
       "      <td>Visualisation</td>\n",
       "      <td>Communes classées différemment avec les bornes QGIS</td>\n",
       "      <td>0.0</td>\n",
       "      <td>% des communes</td>\n",
       "    </tr>\n",
       "    <tr>\n",
       "      <th>10</th>\n",
       "      <td>Visualisation</td>\n",
       "      <td>Amplitude de la classe la plus large (carte des communes)</td>\n",
       "      <td>154</td>\n",
       "      <td>bâtiments</td>\n",
       "    </tr>\n",
       "  </tbody>\n",
       "</table>\n",
       "</div>"
      ],
      "text/plain": [
       "             Type  \\\n",
       "0          Mesure   \n",
       "1          Mesure   \n",
       "2          Mesure   \n",
       "3      Estimation   \n",
       "4      Estimation   \n",
       "5      Estimation   \n",
       "6      Estimation   \n",
       "7      Estimation   \n",
       "8   Visualisation   \n",
       "9   Visualisation   \n",
       "10  Visualisation   \n",
       "\n",
       "                                           Source d'incertitude  \\\n",
       "0             Position des bâtiments (±40 m → tampon 210–290 m)   \n",
       "1                                       Idem, en part du canton   \n",
       "2           Bâtiments touchés à cheval sur une limite communale   \n",
       "3                        Effet du boisement, IC 95 % analytique   \n",
       "4                 Effet du boisement, IC 95 % bootstrap (blocs)   \n",
       "5                        RMSE de validation (IC 95 % bootstrap)   \n",
       "6    Demi-largeur de l'intervalle de prédiction conforme à 90 %   \n",
       "7                   Couverture réelle de l'IP analytique à 90 %   \n",
       "8   Communes changeant de classe avec un tampon de 210 ou 290 m   \n",
       "9           Communes classées différemment avec les bornes QGIS   \n",
       "10    Amplitude de la classe la plus large (carte des communes)   \n",
       "\n",
       "                        Valeur            Unité  \n",
       "0   4 012 – 5 136 (réf. 4 596)        bâtiments  \n",
       "1      29.7 – 38.0 (réf. 34.0)                %  \n",
       "2      121 (2.6 % des touchés)        bâtiments  \n",
       "3           0.80 [0.62 ; 0.98]  pp / point de %  \n",
       "4           0.80 [0.63 ; 1.07]  pp / point de %  \n",
       "5           23.0 [20.7 ; 24.2]               pp  \n",
       "6                        ±38.4               pp  \n",
       "7                           89                %  \n",
       "8                         26.2   % des communes  \n",
       "9                          0.0   % des communes  \n",
       "10                         154        bâtiments  "
      ]
     },
     "execution_count": 25,
     "metadata": {},
     "output_type": "execute_result"
    }
   ],
   "source": [
    "ERREUR_POSITION_M = 40   # 0,2 mm × 200 000 : ordre de grandeur, pas une valeur officielle swisstopo\n",
    "\n",
    "\n",
    "def scenario(distance):\n",
    "    \"\"\"Nombre de bâtiments touchés (total, par commune) pour une distance de zone tampon donnée.\"\"\"\n",
    "    t = tamponner(foret_vd, distance)\n",
    "    p = t.sindex.query(batiments_vd.geometry.values, predicate=\"intersects\")\n",
    "    touches = batiments_vd.iloc[np.unique(p[0])]\n",
    "    return len(touches), compter_points(communes_res, touches.set_geometry(touches.geometry.centroid))\n",
    "\n",
    "\n",
    "d_bas, d_haut = DISTANCE_TAMPON - ERREUR_POSITION_M, DISTANCE_TAMPON + ERREUR_POSITION_M\n",
    "n_bas, comm_bas = scenario(d_bas)\n",
    "n_haut, comm_haut = scenario(d_haut)\n",
    "\n",
    "# Bâtiments touchés qui chevauchent une limite communale\n",
    "limites = shapely.union_all(np.asarray(communes_res.boundary.values, dtype=object))\n",
    "n_chevauchent = int(shapely.intersects(np.asarray(batiments_touches.geometry.values, dtype=object), limites).sum())\n",
    "\n",
    "# Visualisation : changements de classe (bornes fixées à celles du scénario de 250 m)\n",
    "classe_ref = classer(communes_res[\"nb_bat_touches\"], bornes_communes)\n",
    "change_pos = ((classer(comm_bas, bornes_communes) != classe_ref) | (classer(comm_haut, bornes_communes) != classe_ref)).mean()\n",
    "change_qgis = (classer(communes_res[\"nb_bat_touches\"], np.array(BORNES_QGIS[\"communes\"], float)) != classe_ref).mean()\n",
    "amplitude_max = float(np.max(np.diff(bornes_communes)))\n",
    "\n",
    "N = len(batiments_vd)\n",
    "coef_b = modele.params[\"taux_boisement_pct\"]\n",
    "ic_b = ic_analytique.loc[\"taux_boisement_pct\"].values\n",
    "ic_b_boot = np.percentile(coefs_boot[:, 1], q)\n",
    "incertitudes = pd.DataFrame([\n",
    "    [\"Mesure\", f\"Position des bâtiments (±{ERREUR_POSITION_M} m → tampon {d_bas}–{d_haut} m)\",\n",
    "     f\"{espace(n_bas)} – {espace(n_haut)} (réf. {espace(len(batiments_touches))})\", \"bâtiments\"],\n",
    "    [\"Mesure\", \"Idem, en part du canton\", f\"{100*n_bas/N:.1f} – {100*n_haut/N:.1f} (réf. {100*len(batiments_touches)/N:.1f})\", \"%\"],\n",
    "    [\"Mesure\", \"Bâtiments touchés à cheval sur une limite communale\",\n",
    "     f\"{n_chevauchent} ({100*n_chevauchent/len(batiments_touches):.1f} % des touchés)\", \"bâtiments\"],\n",
    "    [\"Estimation\", \"Effet du boisement, IC 95 % analytique\", f\"{coef_b:.2f} [{ic_b[0]:.2f} ; {ic_b[1]:.2f}]\", \"pp / point de %\"],\n",
    "    [\"Estimation\", \"Effet du boisement, IC 95 % bootstrap (blocs)\", f\"{coef_b:.2f} [{ic_b_boot[0]:.2f} ; {ic_b_boot[1]:.2f}]\", \"pp / point de %\"],\n",
    "    [\"Estimation\", \"RMSE de validation (IC 95 % bootstrap)\", f\"{rmse(E):.1f} [{ic_rmse[0]:.1f} ; {ic_rmse[1]:.1f}]\", \"pp\"],\n",
    "    [\"Estimation\", \"Demi-largeur de l'intervalle de prédiction conforme à 90 %\", f\"±{q_conforme:.1f}\", \"pp\"],\n",
    "    [\"Estimation\", \"Couverture réelle de l'IP analytique à 90 %\", f\"{100*couv_analytique:.0f}\", \"%\"],\n",
    "    [\"Visualisation\", f\"Communes changeant de classe avec un tampon de {d_bas} ou {d_haut} m\", f\"{100*change_pos:.1f}\", \"% des communes\"],\n",
    "    [\"Visualisation\", \"Communes classées différemment avec les bornes QGIS\", f\"{100*change_qgis:.1f}\", \"% des communes\"],\n",
    "    [\"Visualisation\", \"Amplitude de la classe la plus large (carte des communes)\", fmt(amplitude_max), \"bâtiments\"],\n",
    "], columns=[\"Type\", \"Source d'incertitude\", \"Valeur\", \"Unité\"])\n",
    "pd.set_option(\"display.max_colwidth\", None)\n",
    "incertitudes"
   ]
  },
  {
   "cell_type": "markdown",
   "id": "0785ce01",
   "metadata": {},
   "source": [
    "### Lecture des résultats au regard de l'hypothèse\n",
    "\n",
    "*(Texte à ajuster d'après les valeurs obtenues ci-dessus.)*\n",
    "\n",
    "- **Relation.** Si l'IC 95 % de l'effet du boisement (analytique **et** bootstrap) ne contient pas 0 et que la régression fait mieux que le modèle naïf en validation croisée, l'hypothèse « les communes plus boisées ont une plus grande part de bâtiments touchés » est soutenue. Si l'IC bootstrap contient 0 alors que l'IC analytique ne le contient pas, la relation n'est solide qu'en apparence : les communes d'un même district ne sont pas des observations indépendantes.\n",
    "- **Prédictions.** L'intervalle de prédiction à 90 % est large (±q pp) : le modèle donne une tendance régionale, pas une valeur fiable commune par commune. Les communes en rouge sur la carte des résidus sont plus exposées que leur boisement ne le laisse prévoir, ce qui s'explique sans doute par la disposition du bâti par rapport aux lisières.\n",
    "- **Incertitude de mesure.** Une erreur de position de ±40 m fait varier le nombre total de bâtiments touchés dans la fourchette du tableau. C'est la source d'incertitude dominante, du même ordre que le choix de la distance du scénario lui-même.\n",
    "\n",
    "**Limites (1–2 phrases si les résultats s'écartent des attentes).** Avec une dizaine de districts, le bootstrap par blocs et la validation croisée reposent sur peu de blocs, d'où des intervalles larges. Par ailleurs, la part de bâtiments touchés est bornée entre 0 et 100 % alors que la régression linéaire ne l'est pas : une régression binomiale (logistique sur les proportions) serait plus adaptée, mais elle rend les intervalles de prédiction moins directs à obtenir."
   ]
  },
  {
   "cell_type": "markdown",
   "id": "29f9c0bc",
   "metadata": {},
   "source": [
![Carte bâtiments touchés](img/Carte_bat_touchés.pdf)
![Carte communes touchées](img/Carte_communes_touchées.pdf)
- On peut constater que les résultats obtenus manuellement via le logiciel QGIS est ceux obtenu par modélisation sont plutôt similaire. les différences sont au niveau des couleurs qui ne sont pas exactement les mêmes et aussi au niveau des légendes qui sont plus complètes dans le résultat de la modélisation.
- De manière générale, les résultats obtenus via la méthode QGIS ou la modélisation réponde à la question de recherche et permet de visualiser combien de bâtiments seraient touché et quelles communes seraient les plus impactées par ces feux de forêts qui se propageraient sur 250 mètres
## Modèle souhaité
- Pour la chaîne de prétraitement, celle-ci est faite avec le Modeleur graphique du logiciel QGIS 4.2
- J’ai choisi un modèle de classification pour ce travail afin qu'il soit plus représentatif et démonstartif sur une carte thématique et que sa lecture soit claire et compréhensible.
