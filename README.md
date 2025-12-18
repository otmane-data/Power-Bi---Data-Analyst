# Projet Power BI - Analyse E-Commerce

## 📊 Vue d'ensemble

Ce projet Power BI fournit une analyse complète des performances de ventes et de rentabilité d'une plateforme e-commerce en Inde. Le tableau de bord offre des insights détaillés sur les ventes, les bénéfices, les comportements des clients et les tendances géographiques.

## 📁 Fichiers de données

### 1. **Orders (1).csv** (502 lignes)
Contient les informations de base des commandes avec les détails clients :
- **Order ID** : Identifiant unique de la commande
- **Order Date** : Date de la commande (format DD-MM-YYYY)
- **CustomerName** : Nom du client
- **State** : État/Province indien
- **City** : Ville de la commande

### 2. **Details1.csv** (1502 lignes)
Contient les détails financiers et produits des commandes :
- **Order ID** : Identifiant de commande (lié à Orders.csv)
- **Amount** : Montant total de la commande (₹)
- **Profit** : Bénéfice réalisé (₹)
- **Quantity** : Nombre d'articles commandés
- **Category** : Catégorie de produit (Electronics, Furniture, Clothing)
- **Sub-Category** : Sous-catégorie spécifique (Phones, Chairs, Saree, etc.)
- **PaymentMode** : Mode de paiement (COD, EMI, Credit Card, UPI)

## 🔗 Relations de données

Les deux fichiers sont liés via **Order ID** :
- Une commande (Orders) peut contenir plusieurs articles (Details)
- Cette structure permet une analyse granulaire des ventes et de la rentabilité

## 📈 Analyses disponibles

### Ventes et Rentabilité
- Montant total des ventes par période, catégorie et région
- Bénéfices par catégorie et sous-catégorie
- Marge bénéficiaire par mode de paiement

### Analyse géographique
- Performances par État et Ville
- Distribution des clients par région
- Carte thermique des ventes en Inde

### Analyse des produits
- Top catégories et sous-catégories
- Tendances de quantité vendue
- Performance par mode de paiement

### Comportement client
- Nombre de commandes par client
- Valeur moyenne des commandes
- Clients récurrents vs nouveaux

## 🛠️ Technologies utilisées

- **Power BI** : Visualisation et analyse des données
- **Power Query** : Transformation et nettoyage des données
- **DAX** : Calculs et mesures avancées

## 📅 Période de données

- **Plage temporelle** : Janvier 2018 - Décembre 2018
- **Nombre de commandes** : 502
- **Nombre de lignes de détail** : 1502

## 🚀 Guide de démarrage

### Prérequis
- Microsoft Power BI Desktop (dernière version)
- Accès aux fichiers CSV

### Étapes de configuration
1. Ouvrir Power BI Desktop
2. Charger `Orders (1).csv` comme première table
3. Charger `Details1.csv` comme deuxième table
4. Créer une relation entre les tables via `Order ID`
5. Configurer les formats de dates et devises
6. Créer les mesures DAX nécessaires
7. Construire les visualisations et tableaux de bord

## � Aperçu du Tableau de Bord

![Tableau de Bord Power BI](Power_BI.png)

## �💡 Recommandations d'analyse

1. **Identifier les tendances saisonnières** dans les ventes
2. **Analyser la profitabilité** par catégorie et mode de paiement
3. **Explorer les régions** à forte et faible performance
4. **Examiner les produits** avec marge négative
5. **Segmenter les clients** pour des stratégies ciblées


