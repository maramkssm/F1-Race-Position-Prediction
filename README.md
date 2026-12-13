# F1 Race Position Prediction

Projet de Machine Learning visant à prédire la position finale d'un pilote en Formule 1 à partir des informations disponibles avant le départ de la course.

## Structure du projet

```text
F1-Race-Position-Prediction/
├── notebooks/
├── data/
│   ├── raw/
│   └── processed/
└── README.md
```

## Données

Les données seront organisées dans `data/raw/` (fichiers sources) et `data/processed/` (données préparées pour l'analyse et la modélisation). La source et sa licence seront précisées ici après validation du jeu de données.

## Notebook

Le notebook principal sera ajouté dans `notebooks/`.

## Méthodologie

L'évaluation suivra une séparation chronologique afin de respecter l'ordre des saisons et d'éviter les fuites de données entre entraînement et test.
