# Plant_Biodiversity_Project

TP1 – Recherche reproductible avec Git, GitHub et Jupyter.

Petit projet d'analyse de données biologiques : on étudie la biomasse de cinq espèces végétales mesurées sur quatre sites, en fonction du climat et de la taille des plantes.

## Auteur

Kouider Oussama et Djebli nizar – Master 1 Biodiversité et Physiologie Végétale, Université Frères Mentouri – Constantine 1.

## Contenu du dépôt

```
Plant_Biodiversity_Project/
├── data/        données brutes (plant_data.csv)
├── notebooks/   notebook d'analyse (analyse.ipynb)
├── results/     tableaux et résultats chiffrés
├── figures/     graphiques exportés
└── README.md
```

## Données

`data/plant_data.csv` : 240 plantes, 7 variables (jeu de données donné à titre d'exemple).

| Variable | Description |
|---|---|
| Species | Espèce végétale |
| Site | Site d'échantillonnage (A à D) |
| Temperature | Température |
| Rainfall | Précipitations |
| Height | Hauteur de la plante |
| Leaf_area | Surface foliaire |
| Biomass | Biomasse |

## Reproduire l'analyse

```bash
git clone https://github.com/ratatons/Plant_Biodiversity_Project.git
cd Plant_Biodiversity_Project
pip install -r requirements.txt
jupyter notebook notebooks/analyse.ipynb      # puis Kernel > Restart and Run All
```

## Méthode

1. Importation du CSV avec Pandas.
2. Nettoyage : vérification des doublons, des valeurs manquantes, des types et des valeurs aberrantes. Les 3 plantes sans biomasse sont retirées (240 → 237 lignes).
3. Analyse : moyennes par espèce et par site, corrélations (globales et par espèce).
4. Figures en noir et blanc, enregistrées dans `figures/`.

Tous les fichiers de `results/` et `figures/` sont régénérés par le notebook.

## Résultats principaux

- *Quercus ilex* a la biomasse moyenne la plus élevée (5,29) et *Juniperus oxycedrus* la plus faible (1,37).
- La surface foliaire est fortement liée à la biomasse (r ≈ 0,86).
- Les corrélations climat / croissance sont proches de zéro quand toutes les espèces sont mélangées, car les espèces réagissent de façon opposée : le climat doit être étudié espèce par espèce.
- Ce sont des corrélations, pas des preuves de causalité.
.