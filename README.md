Prédiction des Ventes en Commerce de Détail – Machine Learning
-Description du projet

Ce projet vise à analyser des données de ventes en commerce de détail et à développer un modèle de Machine Learning capable de prédire les ventes futures.

L’objectif est d’aider à la prise de décision stratégique concernant :

La gestion des stocks

La planification des promotions

L’anticipation des périodes saisonnières

L’optimisation des performances commerciales

Ce projet combine analyse exploratoire, modélisation prédictive et interprétation business.

-Objectifs

Nettoyer et préparer les données

Effectuer une analyse exploratoire (EDA)

Identifier les facteurs influençant les ventes

Construire et comparer plusieurs modèles prédictifs

Valider les performances avec validation croisée

Fournir des recommandations stratégiques

-Description des données

Le dataset contient 2 années de données (2023–2024) avec les variables suivantes :

Date

Magasin

Catégorie de produit

Promotion (0/1)

Ventes (variable cible)

Le dataset inclut :

Effet saisonnier (hausse en novembre/décembre)

Impact des promotions

Variabilité réaliste des ventes

-Technologies utilisées

Python

Pandas

NumPy

Matplotlib

Seaborn

Scikit-learn

Jupyter Notebook

-Analyse Exploratoire (EDA)

Les analyses ont permis d’identifier :

Une forte saisonnalité des ventes

Une augmentation significative pendant les promotions

Des différences importantes entre catégories de produits

Une hausse marquée au 4ᵉ trimestre

-Modèles utilisés
1-Régression Linéaire

Modèle simple

Sert de baseline

2-Random Forest Regressor

Modèle non linéaire

Meilleure performance

Meilleure capacité de généralisation

-Évaluation des performances

Les modèles ont été évalués à l’aide de :

MAE (Mean Absolute Error)

RMSE

R² Score

Validation croisée (K-Fold, 5 folds)

Résultat :

Le modèle Random Forest présente :

Un R² plus élevé

Une erreur plus faible

Une meilleure stabilité (écart-type réduit en validation croisée)

-Importance des variables

Les variables les plus influentes :

Le mois (effet saisonnier)

La promotion

La catégorie de produit

Cela confirme l’impact stratégique des périodes promotionnelles et saisonnières.

-Recommandations Business

Augmenter les stocks avant le 4ᵉ trimestre

Planifier les promotions en période creuse

Adapter les stratégies selon la catégorie

Exploiter la saisonnalité pour optimiser les revenus