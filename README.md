\# Football Analytics — Clustering de joueurs FIFA 24



\## Objectif

Identifier automatiquement des profils de joueurs à partir de leurs statistiques

FIFA 24 en utilisant des techniques de Machine Learning non supervisé.



\## Résultats

5 profils identifiés sur 16 305 joueurs :



| Profil | Effectif | Caractéristiques |

|--------|----------|-----------------|

| Défenseurs latéraux | 4 276 | Défense + mobilité |

| Milieux box-to-box | 3 362 | Polyvalence offensive/défensive |

| Ailiers rapides | 2 986 | Vitesse + technique |

| Attaquants | 2 926 | Finition + dribble |

| Défenseurs centraux | 2 755 | Physique + défense |



\## Pipeline

1\. \*\*EDA\*\* — exploration de 109 variables, filtrage FC 24, analyse des distributions

2\. \*\*Preprocessing\*\* — StandardScaler, sélection de 17 features

3\. \*\*PCA\*\* — réduction à 2 composantes (71.7% de variance expliquée)

4\. \*\*K-means\*\* — k=5 sélectionné par méthode du coude + silhouette



\## Limites

\- Haaland classé "Ailier rapide" au lieu d'"Attaquant" (stats de pace/dribble élevées)

\- Van Dijk classé "Milieu box-to-box" (stats techniques atypiques pour un DC)



\## Stack

Python · pandas · NumPy · scikit-learn · matplotlib · seaborn



\## Structure

