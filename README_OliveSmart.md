# OliveSmart --- Prévision du rendement oléicole

```{=html}
<p align="center">
```
`<strong>`{=html}Prévision du rendement de l'olivier à partir de données
historiques, climatiques et satellitaires`</strong>`{=html}`<br>`{=html}
Machine Learning · Analyse de données agricoles · NDVI · Séries
temporelles
```{=html}
</p>
```

------------------------------------------------------------------------

## Présentation

**OliveSmart** est un projet académique d'étude et d'expérimentation
consacré à la prévision du rendement de l'olivier avant la fin d'une
campagne agricole.

L'objectif est d'évaluer dans quelle mesure la combinaison de trois
familles d'informations peut contribuer à estimer le rendement oléicole
:

-   **Historique agricole** : rendements des campagnes précédentes et
    phénomène d'alternance.
-   **Données climatiques** : température, précipitations, humidité et
    rayonnement solaire.
-   **Données satellitaires** : indice de végétation **NDVI** issu du
    produit MODIS.

Le projet compare plusieurs modèles de régression et d'apprentissage
automatique à des méthodes de référence simples fondées sur les
rendements historiques. Il étudie également trois horizons de prévision
afin de mesurer l'intérêt des informations disponibles à différents
moments de la campagne.

> **Périmètre de l'étude :** les observations sont agrégées au niveau
> **pays × campagne agricole**. OliveSmart ne réalise donc pas, dans
> cette version, de prédiction à l'échelle d'une exploitation ou d'une
> parcelle.

## Objectifs

1.  Constituer un jeu de données réunissant rendements, climat et NDVI.
2.  Préparer et contrôler les données afin de construire des variables
    utilisables avant la récolte.
3.  Comparer plusieurs modèles sur un découpage chronologique train /
    validation / test.
4.  Évaluer les modèles par rapport à des baselines historiques.
5.  Étudier l'apport potentiel du NDVI et l'importance des variables.
6.  Identifier les limites de l'approche et les améliorations
    nécessaires pour une étude plus robuste.

## Données utilisées

L'étude couvre **10 pays méditerranéens** sur **33 campagnes, de 1990 à
2022**. Le jeu de données final contient **330 observations
pays-campagne**. Le notebook exploite également une table mensuelle de
**3 960 lignes**.

  ---------------------------------------------------------------------------------------------------------
  Source                                                    Informations exploitées Utilisation
  --------------------------------------------------------- ----------------------- -----------------------
  [FAOSTAT](https://www.fao.org/faostat/)                   Rendement des olives,   Variable cible et
                                                            en kg/ha                historique des
                                                                                    rendements

  [NASA POWER](https://power.larc.nasa.gov/)                Température,            Variables climatiques
                                                            précipitations,         
                                                            humidité et rayonnement 

  [MODIS                                                    NDVI mensuel,           Indicateur satellitaire
  MOD13A3](https://lpdaac.usgs.gov/products/mod13a3v061/)   résolution spatiale de  de l'état de la
                                                            1 km                    végétation
  ---------------------------------------------------------------------------------------------------------

**Pays étudiés :** Algérie, Égypte, Grèce, Italie, Maroc, Portugal,
Espagne, Syrie, Tunisie et Turquie.

### Précautions liées aux données

-   Le rendement est une statistique nationale annuelle, et non une
    mesure par verger.
-   Les variables climatiques et le NDVI sont représentés par une
    localisation/agrégation par pays ; ils ne décrivent pas toute
    l'hétérogénéité territoriale.
-   Le NDVI présente environ **31,4 % de valeurs manquantes**,
    principalement dans les premières années de la période étudiée.
-   La zone d'agrégation du NDVI peut inclure d'autres types de
    végétation que les oliveraies.

Ces limites sont importantes pour interpréter les résultats et ne pas
généraliser les conclusions à l'échelle d'une parcelle.

## Méthodologie

### 1. Préparation et construction des variables

Les données sont contrôlées, harmonisées et organisées par pays et
campagne. La campagne agricole est considérée de **novembre à octobre**.
Les variables explicatives sont construites uniquement à partir des mois
déjà observés à la date de prévision, afin de limiter les fuites
d'information (*data leakage*).

### 2. Horizons de prévision

  ------------------------------------------------------------------------
  Horizon                           Période observée Interprétation
  --------------------- ---------------------------- ---------------------
  **H-6**                              6 mois sur 12 Prévision environ six
                                                     mois avant la fin de
                                                     la campagne

  **H-3**                              9 mois sur 12 Prévision environ
                                                     trois mois avant la
                                                     fin de la campagne

  **H-1**                             11 mois sur 12 Prévision environ un
                                                     mois avant la fin de
                                                     la campagne
  ------------------------------------------------------------------------

Le mois d'octobre n'est pas utilisé dans les variables de ces horizons.

### 3. Transformation de la cible

Les modèles apprennent un écart relatif par rapport à la moyenne des
deux rendements précédents :

\[ z =
`\log`{=tex}`\left`{=tex}(`\frac{y}{(y_1+y_2)/2}`{=tex}`\right`{=tex})
\]

La prédiction est ensuite reconvertie en rendement, en kg/ha. Cette
transformation vise à apprendre la variation par rapport à l'historique
récent plutôt qu'à modéliser directement les niveaux absolus très
différents entre pays.

### 4. Découpage chronologique

  Ensemble            Période   Nombre d'observations
  -------------- ------------ -----------------------
  Entraînement     1990--2012                     230
  Validation       2013--2016                      40
  Test             2017--2022                      60

Le découpage respecte l'ordre temporel. Les dix pays sont toutefois
présents dans les trois partitions : cette expérience évalue la
généralisation vers des **campagnes futures pour les pays connus**, et
non vers des pays totalement inconnus.

### 5. Modèles comparés

-   **Ridge Regression** : régression linéaire régularisée (L2).
-   **Random Forest** : ensemble d'arbres de décision.
-   **XGBoost** : méthode de gradient boosting fondée sur des arbres.
-   **MLP (Multi-Layer Perceptron)** : réseau de neurones entièrement
    connecté.

Les modèles sont comparés à plusieurs baselines, notamment la
persistance du dernier rendement et la moyenne des deux rendements
précédents.

### 6. Évaluation

Les principales métriques sont :

-   **MAE** : erreur absolue moyenne, en kg/ha.
-   **RMSE** : racine de l'erreur quadratique moyenne, en kg/ha.
-   **R²** : coefficient de détermination.
-   **Biais** : différence moyenne entre rendement prédit et rendement
    réel.
-   **sMAPE** et **R² sur l'écart relatif** : métriques complémentaires
    présentées dans le notebook.

## Résultats principaux

La conclusion centrale de l'expérience est volontairement nuancée :
**aucun des quatre modèles étudiés ne dépasse la baseline "moyenne des
deux rendements précédents" sur le jeu de test**.

La baseline obtient une **MAE de 429 kg/ha** sur le test. Les MAE des
modèles sont les suivantes :

  Modèle                                   H-6       H-3       H-1
  ---------------------------------- --------- --------- ---------
  Baseline --- moyenne de y1 et y2     **429**   **429**   **429**
  Ridge                                    524       477       479
  Random Forest                            492       511       485
  XGBoost                                  477       467       466
  MLP                                      488       608       722

*MAE en kg/ha ; valeurs arrondies.*

### Interprétation

-   La moyenne des deux rendements précédents constitue la meilleure
    référence en MAE sur le test.
-   **XGBoost** est le modèle appris le plus stable entre les trois
    horizons, mais reste moins performant que la baseline.
-   Le **MLP** obtient des résultats intéressants sur certaines
    validations, mais se dégrade sur le test, particulièrement à H-1.
-   Les résultats ne permettent pas de désigner un modèle gagnant ni
    d'affirmer que les variables climatiques et satellitaires améliorent
    la prévision dans ce protocole.

### Expérience avec le NDVI

L'apport du NDVI a été étudié sur des observations communes afin de
rendre la comparaison plus équitable. Certains gains apparaissent
lorsque les hyperparamètres sont réglés séparément, mais ils
disparaissent avec des hyperparamètres identiques dans la comparaison
correspondante. **Un bénéfice robuste du NDVI n'est donc pas démontré
par cette expérience.**

### Limite d'interprétation du test

Le jeu de test a été consulté au cours du développement des expériences.
Ses résultats doivent donc être interprétés avec prudence et ne doivent
pas être présentés comme une validation finale totalement indépendante.
Une nouvelle évaluation sur un test resté strictement isolé serait
nécessaire.

## Structure du dépôt

Organisation recommandée des fichiers à placer à la racine du dépôt :

``` text
OliveSmart/
├── README.md
├── article/
│   └── OliveSmart_Research_Article.pdf
├── notebook/
│   └── OliveSmart_notebook_livrable2.ipynb
├── presentation/
│   └── OliveSmart_Presentation_Amelioree.pptx
└── dataset/
    └── dataset_10pays.csv
```

Adaptez les noms ou les dossiers si vous choisissez une autre
organisation. Le notebook lit actuellement le fichier
`dataset_10pays.csv` avec un chemin relatif : placez-le dans le même
dossier que le notebook ou adaptez le chemin de chargement dans le
notebook.

## Contenu du projet

  -----------------------------------------------------------------------
  Ressource                           Description
  ----------------------------------- -----------------------------------
  **Article de recherche**            Présentation du contexte, de l'état
                                      de l'art, de la méthodologie, des
                                      expériences et de leurs limites.

  **Notebook Jupyter**                Pipeline d'analyse, préparation des
                                      données, feature engineering,
                                      entraînement, réglage et évaluation
                                      des modèles.

  **Présentation**                    Synthèse visuelle du projet, de la
                                      démarche expérimentale et des
                                      résultats.

  **Dataset**                         Données consolidées utilisées par
                                      le notebook. Consulter les sources
                                      originales pour les données de
                                      référence.
  -----------------------------------------------------------------------

## Exécuter le notebook

### Prérequis

-   Python 3.10 ou version ultérieure (l'environnement d'origine du
    notebook est indiqué dans son annexe).
-   Jupyter Notebook ou JupyterLab.
-   Le fichier `dataset_10pays.csv`.

### Installation

Depuis un terminal, créez et activez un environnement virtuel, puis
installez les bibliothèques utilisées :

``` bash
python -m venv .venv
```

Sous Windows :

``` bash
.venv\Scripts\activate
```

Sous macOS / Linux :

``` bash
source .venv/bin/activate
```

Installez les dépendances :

``` bash
pip install numpy pandas matplotlib scipy scikit-learn xgboost jupyter
```

### Lancement

Placez le dataset à l'emplacement attendu par le notebook, puis lancez :

``` bash
jupyter notebook
```

Ouvrez `OliveSmart_notebook_livrable2.ipynb` et exécutez les cellules
dans l'ordre.

> **Calcul :** les expériences documentées utilisent scikit-learn et
> XGBoost avec le `hist` tree method sur CPU ; aucun GPU n'est requis
> pour reproduire cette configuration. Les versions exactes des
> bibliothèques et les informations d'exécution sont consignées dans
> l'annexe du notebook. Les durées peuvent varier selon la machine.

## Équipe

Projet réalisé dans le cadre de la formation **5IIR -- 2DSI, EMSI
Marrakech**.

-   **Amine Bella**
-   **Ilyass Ait Ouahman**

## Limites et perspectives

Les résultats doivent être considérés comme une étude expérimentale et
pédagogique, et non comme un système de prévision agricole prêt à être
utilisé en production.

Les principales pistes d'amélioration sont :

-   Collecter des données plus détaillées à l'échelle régionale ou
    parcellaire.
-   Intégrer des informations sur les sols, l'irrigation et les
    pratiques agricoles.
-   Améliorer la couverture et le traitement des données satellitaires
    manquantes.
-   Tester la généralisation sur des pays absents de l'entraînement.
-   Mettre en place des validations temporelles glissantes et un jeu de
    test final strictement isolé.
-   Étudier des modèles probabilistes capables de fournir des
    intervalles d'incertitude.

## Remerciements et sources de données

Nous remercions les organismes qui mettent à disposition les données
utilisées dans cette étude :

-   [FAOSTAT --- Food and Agriculture
    Organization](https://www.fao.org/faostat/)
-   [NASA POWER](https://power.larc.nasa.gov/)
-   [NASA LP DAAC --- MODIS
    MOD13A3](https://lpdaac.usgs.gov/products/mod13a3v061/)

------------------------------------------------------------------------

```{=html}
<p align="center">
```
`<strong>`{=html}OliveSmart`</strong>`{=html}`<br>`{=html} Projet
académique --- EMSI Marrakech --- 2026
```{=html}
</p>
```
