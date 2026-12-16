# TP 3 — Comparaison des modèles

## Résultats des normalisations

| Modèle | StandardScaler | RobustScaler | MinMaxScaler |
|---|---:|---:|---:|
| Logreg | 0.390 | 0.390 | 0.390 |
| HGB | 0.426 | 0.426 | 0.426 |
| RF | 0.416 | 0.416 | 0.416 |
| KNN | 0.334 | 0.317 | 0.347 |

## Meilleurs hyperparamètres

- Logreg : C = 1.0
- HGB : learning_rate = 0.05, max_depth = None
- RF : max_depth = None, min_samples_leaf = 5
- KNN : n_neighbors = 100

## Réponses aux questions

### 1. Quel modèle est le plus sensible à la normalisation ?

KNN est le plus sensible car il utilise les distances entre les données. HGB et Random Forest sont peu sensibles à la normalisation car ils utilisent des arbres de décision et des seuils.

### 2. Pourquoi KNN est-il moins performant avec RobustScaler ?

La colonne pdays contient beaucoup de valeurs égales à -1. Son écart interquartile est nul. Après transformation, certaines grandes valeurs peuvent donc dominer le calcul des distances.

### 3. Que faire lorsque le meilleur k est au bord de la grille ?

Il faut élargir la grille en essayant par exemple 150, 200 et 300 voisins, puis comparer les résultats en validation croisée.

### 4. Pourquoi effectuer la recherche uniquement sur le train ?

Pour éviter les fuites de données. Le jeu de validation sert à choisir le modèle et son seuil, tandis que le jeu de test sert à mesurer sa performance finale.

## Qualité du code

- Ruff : All checks passed!
- Pytest : 36 passed.
- Les tests vérifient la préparation des données, les probabilités, les coûts métier et les hyperparamètres.

## Conclusion

HGB obtient la meilleure PR AUC en validation croisée, avec un score de 0.426, quelle que soit la normalisation utilisée. Le choix final sera confirmé avec le coût métier enregistré dans MLflow.
## Résultats MLflow

| Modèle | Coût de validation | PR AUC CV | Seuil |
|---|---:|---:|---:|
| HGB | 28 435 € | 0.426 | 0.1 |
| RF | 29 585 € | 0.416 | 0.1 |
| Logreg | 32 110 € | 0.390 | 0.1 |
| KNN | 32 325 € | 0.334 | 0.1 |

Nous retenons HGB car son coût de validation est le plus faible.
Le jeu de test reste réservé à l'évaluation finale du modèle.