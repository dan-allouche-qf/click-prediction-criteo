# Projet de Statistiques Appliquées - Prédiction de Clic Criteo

## Description du Projet

Ce projet a été réalisé dans le cadre du projet de statistiques appliquées de l'ENSAE (École Nationale de la Statistique et de l'Administration Économique) en partenariat avec **Criteo**, leader mondial du commerce marketing.

### Objectif

L'objectif principal est de construire un **modèle de prédiction de clic** sur des bannières publicitaires avec des contraintes strictes :
- **Temps de prédiction** : inférieur à 50 millisecondes
- **Optimisation du profit** : maximiser le profit de Criteo en achetant les bonnes bannières publicitaires

### Contexte Métier

Criteo opère dans le domaine du **Personalized Retargeting** :
1. Un internaute visite un site partenaire (ex: Fnac)
2. Criteo enregistre son parcours via des cookies
3. L'internaute navigue sur un autre site (ex: L'Équipe) qui vend des espaces publicitaires
4. Une plateforme **RTB (Real-Time Bidding)** met aux enchères ces espaces
5. **Criteo a 50 millisecondes** pour :
   - Analyser le profil de l'internaute
   - Estimer la probabilité de clic
   - Décider d'acheter ou non la bannière publicitaire

**Modèle économique** : Criteo n'est rémunéré que si l'internaute clique sur la bannière.

---

## Structure du Projet

```
StatApp/
├── README.md
└── rapport_final_Criteo.pdf  # Rapport complet du projet
```

**Note** : Les données d'entraînement et de test utilisées pour ce projet sont propriétaires de Criteo et ne sont pas incluses dans ce repository. Le rapport PDF contient tous les détails de la méthodologie, des résultats et des analyses.

---

## Base de Données

### Caractéristiques

- **Taille** : ~1 700 000 observations d'entraînement
- **Variables** : 46 variables initiales
- **Variable cible** : `is_display_clicked` (binaire : clic ou non-clic)

### Variables Principales

| Variable | Description |
|----------|-------------|
| `partnerid` | ID du client de Criteo |
| `campaignid` | ID d'une campagne publicitaire |
| `device_type` | Type d'appareil (Desktop, iPad, iPhone, etc.) |
| `contextid` | Note de Criteo des utilisateurs |
| `display_height`, `display_width` | Dimensions de la bannière |
| `user_country` | Pays de l'utilisateur |
| `rtbtypeid` | Type de plateforme RTB |
| `valueperclick` | Revenu par clic pour Criteo |
| `zonecostineuro` | Coût de la bannière en euros |

---

## Méthodologie

### 1. Pré-traitement des Données

- **Gestion des valeurs manquantes** :
  - Variables catégorielles : remplacement par -1
  - Variables quantitatives : remplacement par la médiane
  
- **Nettoyage** :
  - Suppression des observations où `zonecostineuro > valueperclick`
  - Traitement des outliers pour `display_width` et `display_height`
  - Conversion de `zonecostineuro` de CPM à euros (division par 1000)
  
- **Création de variables** :
  - `displaywidth/height+2` : ratio largeur/(hauteur+2)
  - `displaywidth*height` : surface de la bannière

### 2. Sélection de Variables

Trois méthodes comparées :
- **SelectKBest** : sélection univariée basée sur les tests F
- **RFECV** : élimination récursive avec validation croisée
- **SelectFromModel** : sélection basée sur l'importance des features

### 3. Algorithmes de Machine Learning Testés

1. **Régression Logistique (LOGIT)**
2. **Random Forest**
3. **K-Nearest Neighbors (KNN)**
4. **Support Vector Machine (SVM)**
5. **Réseau de Neurones (Multi-Layer Perceptron)**

### 4. Traitement du Déséquilibre des Classes

Le problème présente un **déséquilibre majeur** (beaucoup plus de non-clics que de clics).

**Méthodes testées** :
- **Undersampling** : Random Under Sampler (RUS)
- **Oversampling** : Random Over Sampler (ROS)
- **SMOTE** : Synthetic Minority Oversampling Technique
- **SMOTETomek** : Combinaison SMOTE + Tomek Links
- **Class Weights** : Pondération des classes dans les algorithmes

### 5. Métriques d'Évaluation

#### Métriques Utilisées

1. **AUC Score** : Aire sous la courbe ROC
2. **F-β Scores** : 
   - F2 score (β=2) : privilégie le recall
   - F3 score (β=3) : privilégie encore plus le recall
3. **Métrique Profit** :
   ```
   Profit = (valueperclick - zonecostineuro) × clics réels
   Profit_prédit = valueperclick × prédictions × clics réels - zonecostineuro × prédictions
   Score = Profit_prédit / Profit_idéal
   ```

---

## Résultats Principaux

### Modèle Final Retenu

**Régression Logistique avec Class Weights optimisés** (poids de 20 sur la classe 1)

#### Performance
- **Profit réalisé** : 68% du profit idéal
- **Temps de prédiction médian** : 38 millisecondes
- **Contrainte temporelle** : Respectée (< 50 ms)

### Comparaison avec les Autres Modèles

| Modèle | Temps de prédiction (médiane) | Profit (% idéal) | Statut |
|--------|------------------------------|------------------|--------|
| **Régression Logistique (Class Weight=20)** | **< 40 ms** | **68%** | **Retenu - Optimal** |
| Réseau de Neurones (RUS) | ~41 ms | 59% | Valeurs extrêmes > 50ms |
| Random Forest | > 3 800 ms | - | Trop lent pour RTB |
| Réseau de Neurones (ROS/SMOTE/CW) | > 50 ms | - | Trop lent pour RTB |

**Note** : Le poids de 20 sur la classe des clics a été optimisé empiriquement pour maximiser le profit tout en respectant la contrainte temporelle de 50 ms.

### Optimisation de la Quantité de Données

**Conclusion importante** : Entraîner le modèle sur **10% de la base** suffit pour obtenir des performances satisfaisantes, ce qui réduit significativement le temps d'apprentissage.

---

## Documentation

Le rapport complet du projet est disponible dans le fichier **`rapport_final_Criteo.pdf`**. Il contient :

- Description détaillée de la base de données et des variables
- Statistiques descriptives complètes
- Méthodologie de sélection de variables
- Détails de l'implémentation de tous les algorithmes testés
- Résultats détaillés avec visualisations
- Analyse des temps de prédiction
- Optimisation de la quantité de données

### Technologies Utilisées

Ce projet a été réalisé avec les technologies suivantes :

```bash
# Bibliothèques Python principales
pandas          # Manipulation de données
numpy           # Calculs numériques
scikit-learn    # Machine Learning
matplotlib      # Visualisations
statsmodels     # Modèles statistiques
imbalanced-learn # Traitement des données déséquilibrées
```

### Méthodologie de Code

Bien que le code source ne soit pas inclus dans ce repository (les données étant propriétaires), la méthodologie complète est documentée dans le rapport PDF. Les principales étapes incluent :

1. **Pré-traitement des données** : Nettoyage, gestion des valeurs manquantes, création de variables dérivées
2. **Sélection de variables** : SelectKBest, RFECV, SelectFromModel
3. **Modélisation** : Régression logistique, Random Forest, KNN, SVM, Réseaux de neurones
4. **Traitement du déséquilibre** : Undersampling, Oversampling, SMOTE, Class Weights
5. **Évaluation** : Métriques AUC, F-β scores, métrique profit personnalisée
6. **Optimisation** : Temps de prédiction, quantité de données

---

## Visualisations Clés

Le rapport contient plusieurs visualisations importantes :
- **Figure 12** : Boxplots des temps de prédiction par algorithme
- **Figure 13** : Évolution des scores en fonction de la quantité de données
- Graphiques de sélection de variables
- Analyses statistiques descriptives

---

## Points Clés du Projet

### Défis Rencontrés

1. **Déséquilibre des classes** : Sur-représentation massive des non-clics
2. **Contrainte temporelle** : 50 ms maximum pour la prédiction
3. **Optimisation du profit** : Nécessité de maximiser le profit, pas seulement l'accuracy

### Solutions Apportées

1. **Métriques adaptées** : Utilisation de métriques business (profit) plutôt que seulement accuracy
2. **Class Weights** : Pondération efficace des classes sans perte de données
3. **Sélection de variables** : Réduction de la dimensionnalité pour accélérer la prédiction
4. **Optimisation des données** : Utilisation de 10% de la base suffit pour de bonnes performances

### Enseignements

- Importance d'une **méthodologie rigoureuse** en Data Science
- Nécessité d'adapter les **métriques au problème métier**
- Les **contraintes opérationnelles** (temps) peuvent influencer le choix du modèle
- Les **solutions simples** (régression logistique) peuvent surpasser des modèles complexes

---

## Auteurs

- **Dan ALLOUCHE**
- **Daniel AMAR**
- **Ryan BOUSTANY**
- **Nathan BOYER**

**Encadrants** : M. GESLIN et M. RIEU

**Année** : 2019-2020

**École** : ENSAE - IP PARIS

---

## Bibliographie

- Chollet, F. (2017). *Deep Learning with Python*
- Guido, S. (2018). *Le Machine learning avec Python*
- Jakobowicz, E. (2018). *Python pour le data scientist*
- Documentation Scikit-learn : https://scikit-learn.org/stable/
- Documentation Imbalanced-learn : https://imbalanced-learn.readthedocs.io/

---

## Notes

- Ce projet a été réalisé dans le cadre académique de l'ENSAE
- Les données d'entraînement et de test sont propriétaires de Criteo et ne sont pas publiques
- Le code source n'est pas inclus dans ce repository pour des raisons de confidentialité
- Le rapport complet avec tous les détails méthodologiques est disponible dans `rapport_final_Criteo.pdf`

---

## Évolutions Possibles

- Implémentation de modèles plus récents (XGBoost, LightGBM)
- Exploration de techniques de feature engineering plus avancées
- Optimisation hyperparamétrique plus poussée
- Mise en production avec API REST pour les prédictions en temps réel

---

**Dernière mise à jour** : 2020

