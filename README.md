# Prédiction des ventes en commerce de détail – Machine Learning

## Description du projet

Ce projet a pour objectif d’analyser des données de ventes en commerce de détail et de développer un modèle de Machine Learning capable de prédire les ventes futures.

L’analyse permet d’identifier les facteurs influençant les performances commerciales et d’aider à la prise de décision stratégique en matière de :

- Gestion des stocks  
- Planification des promotions  
- Anticipation des périodes saisonnières  
- Optimisation des revenus  

---

## Objectifs

- Nettoyer et préparer les données
- Réaliser une analyse exploratoire (EDA)
- Identifier les variables influentes
- Construire et comparer plusieurs modèles prédictifs
- Évaluer la performance via validation croisée
- Fournir des recommandations business

---

## Description des données

Le dataset contient 2 années de données (2023–2024) et inclut les variables suivantes :

- **Date**
- **Magasin**
- **Catégorie de produit**
- **Promotion (0/1)**
- **Ventes** (variable cible)

Les données intègrent :

- Effets saisonniers (hausse en novembre et décembre)
- Impact des promotions
- Variabilité réaliste des ventes

---

## Analyse exploratoire (EDA)

L’analyse a permis d’identifier :

- Une forte saisonnalité des ventes
- Un impact significatif des promotions
- Des différences de performance entre catégories
- Une hausse marquée au 4ᵉ trimestre

---

## Modèles utilisés

### 1-Régression Linéaire
- Modèle de base (baseline)
- Permet une première estimation des ventes

### 2-Random Forest Regressor
- Modèle non linéaire
- Meilleure capacité de généralisation
- Meilleure performance globale

---

## Évaluation des performances

Les modèles ont été évalués avec :

- MAE (Mean Absolute Error)
- RMSE
- R² Score
- Validation croisée (K-Fold, 5 folds)

### Résultat :

Le modèle **Random Forest** présente :

- Un R² plus élevé
- Une erreur plus faible
- Une meilleure stabilité en validation croisée

---

## Importance des variables

Les variables les plus influentes sont :

- Le mois (effet saisonnier)
- La promotion
- La catégorie de produit

Ces résultats confirment l’importance stratégique des périodes promotionnelles et saisonnières.

---

## Recommandations stratégiques

- Augmenter les stocks avant le 4ᵉ trimestre
- Optimiser le calendrier promotionnel
- Adapter la stratégie selon les catégories les plus performantes
- Exploiter les périodes saisonnières pour maximiser les revenus

---

## Technologies utilisées

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

---

## Structure du projet

prediction-ventes-retail-ml/
│
├── data/
│   └── ventes_retail.csv
│
├── notebooks/
│   └── analyse_ventes.ipynb
│
├── README.md
└── requirements.txt

---

## Comment exécuter le projet

1. Cloner le repository :

git clone https://github.com/simoach84/prediction-ventes-retail-ml.git

2. Installer les dépendances :

pip install -r requirements.txt

3. Lancer le notebook :

jupyter notebook

---

## Auteur

Mohammed Achoch  
Étudiant en Science des Données Appliquées  
Intéressé par l’analyse de données, le Machine Learning et la data appliquée au commerce et à la finance.
