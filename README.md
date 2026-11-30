#  🚗 Analyse Exploratoire et Modélisation des Prix de Véhicules d'Occasion (CarDekho)
## 1. Contexte et Problématique

Le marché de l'automobile d'occasion présente une forte asymétrie d'information. L'objectif de cette étude est d'analyser les déterminants principaux du prix de revente (`selling_price`) à partir d'un jeu de données issu de la plateforme **CarDekho** (4 340 véhicules), afin de répondre aux questions suivantes :
1. Quelle est la structure statistique des prix de revente et comment corriger leur asymétrie ?
2. Quelles variables (âge, kilométrage, marque, motorisation) expliquent le mieux la décote d'un véhicule ?
3. Quel est l'impact réel du type de carburant (Diesel vs Essence) à âge et kilométrage équivalents ?

---

## 2. Méthodologie et Pipeline d'Analyse

L'analyse suit une démarche rigoureuse en 5 étapes :

1. **Audit et Nettoyage des Données :**
   * Jeu de données initial : **4 340 observations** et 5 variables retenues (`name`, `year`, `selling_price`, `km_driven`, `fuel`).
   * Suppression de **767 doublons exacts** (aucune valeur manquante détectée).
   * Filtrage des valeurs aberrantes (*outliers*) par la méthode de l'écart interquartile (**IQR**, intervalle $[Q_1 - 1.5 \times \text{IQR} ; Q_3 + 1.5 \times \text{IQR}]$) sur le prix et le kilométrage (-290 lignes).
   * Échantillon final nettoyé : **3 283 véhicules**.

2. **Ingénierie des Variables (*Feature Engineering*) :**
   * `age` : Ancienneté du véhicule calculée par rapport à 2026 (`2026 - year`, bornée à 1 an minimum).
   * `km_an` : Intensité d'utilisation annuelle (`km_driven / age`).
   * `marque` : Extraction du constructeur à partir du nom complet du modèle.
   * `log_prix` : Transformation logarithmique $\log(1 + \text{selling\_price})$ pour normaliser la distribution.

3. **Analyse Univariée et Normalisation :**
   * Étude des indicateurs de tendance centrale (médiane : 330 000) et de dispersion (IQR : 355 000).
   * Réduction du coefficient d'asymétrie (*skewness*) de **0.87** (données brutes) à **-0.48** après transformation logarithmique.

4. **Analyse Multivariée et Importance des Variables :**
   * Matrices de corrélation de **Pearson** (relations linéaires) et de **Spearman** (relations monotones non linéaires).
   * Entraînement d'un modèle **Random Forest Regressor** (200 arbres) pour hiérarchiser le pouvoir prédictif des variables.

5. **Modélisation Économétrique (OLS) :**
   * Régression linéaire multiple sur $\log(1 + \text{prix})$ incluant l'âge, le kilométrage et le carburant pour isoler l'effet pur de la motorisation *ceteris paribus* (toutes choses égales par ailleurs).

---

## 3. Résultats Clés et Visualisations

| Facteur étudié | Indicateur statistique | Résultat observé | Interprétation métier |
| :--- | :--- | :--- | :--- |
| **Âge du véhicule** | Corrélation de Spearman | **-0.71** | Principal facteur de dépréciation du prix. |
| **Importance globale (RF)** | Part d'importance | **49.7 %** | L'âge domine largement la marque (21.0 %), le kilométrage (19.2 %) et le carburant (10.1 %). |
| **Kilométrage total** | Corrélation de Spearman | **-0.30** | Impact négatif modéré, souvent corrélé à l'âge. |
| **Motorisation (Essence vs Diesel)** | Coefficient OLS ($p < 10^{-124}$) | **-36.1 %** | À âge et kilométrage égaux, un véhicule Essence se vend 36.1 % moins cher qu'un Diesel. |

---

## 4. Installation et Exécution

Pour reproduire cette analyse en local :

```bash
# 1. Cloner le dépôt
git clone [https://github.com/](https://github.com/)[ton-username]/car-dekho-price-analysis.git
cd car-dekho-price-analysis

# 2. Installer les dépendances
pip install -r requirements.txt

# 3. Lancer Jupyter Notebook
jupyter notebook notebooks/analyse_prix_voitures.ipynb# Automobile
