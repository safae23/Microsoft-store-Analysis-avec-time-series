# Microsoft Store Analysis avec Time Series

## Description du projet

Ce projet a pour objectif d’analyser les **ventes du Microsoft Store** et de **prédire les tendances futures** à l’aide de modèles de **séries temporelles**.
Le notebook présente tout le pipeline d’analyse : de la **préparation des données** à la **modélisation prédictive**, en passant par la **visualisation** et l’**interprétation des résultats**.

---

## Technologies et bibliothèques utilisées

- **Python 3.x**
- **Pandas**, **NumPy** — manipulation et nettoyage des données
- **Matplotlib**, **Seaborn**, **Plotly** — visualisations dynamiques et statistiques
- **Statsmodels**, **Prophet**, **ARIMA** — modélisation des séries temporelles
- **Scikit-learn** — préparation, normalisation et évaluation des modèles
- **Jupyter Notebook** — environnement d’expérimentation et de présentation

---

## Étapes du projet

### 1️⃣ Préparation et nettoyage des données

* Chargement du dataset contenant les ventes du Microsoft Store.
* Suppression des doublons, gestion des valeurs manquantes.
* Conversion des colonnes de date en format temporel.
* Agrégation des ventes par jour / mois / catégorie de produits.

---

### 2️⃣ Analyse exploratoire (EDA)

* Analyse descriptive des ventes et des produits.
* Étude de la saisonnalité, des pics de ventes et des tendances.
* Visualisations interactives (courbes temporelles, histogrammes, heatmaps).
* Analyse des corrélations entre variables (produits, régions, périodes).

---

### 3️⃣ Modélisation temporelle

Plusieurs modèles ont été testés pour **prédire les ventes futures** :

* **ARIMA / SARIMA** : modélisation classique de séries temporelles.
* **Facebook Prophet** : détection automatique des tendances et saisonnalités.
* **Moving Average & Exponential Smoothing** : modèles de base pour comparaison.

Chaque modèle a été évalué selon :

* la **précision des prévisions**
* la **capacité à suivre la saisonnalité**
* la **stabilité des résultats**

---

### 4️⃣ Évaluation et comparaison

Les modèles ont été comparés à l’aide de métriques standards :

* **MAE** (Mean Absolute Error)
* **RMSE** (Root Mean Squared Error)
* **MAPE** (Mean Absolute Percentage Error)

Les résultats sont visualisés sous forme de :

* Courbes réelles vs prédites
* Distribution des erreurs de prévision
* Graphiques d’évolution temporelle

---

## Résultats attendus

Les modèles Prophet et SARIMA ont montré les **meilleures performances** sur les données du Microsoft Store, capturant correctement :

* les **tendances de croissance** globales,
* les **variations saisonnières mensuelles**,
* et les **pics de ventes** durant certaines périodes (ex. promotions, fêtes).

Les prévisions obtenues permettent d’anticiper la demande et d’optimiser les stocks et la stratégie commerciale.

---

## Visualisations générées

* Courbe temporelle des ventes globales 
* Heatmap mensuelle des ventes par produit 
* Comparaison entre ventes réelles et prédites 
* Histogramme des erreurs de prédiction 
