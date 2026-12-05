# Entrepôt de Données SQL & Tableau de Bord Analytique des Ventes

## Présentation du projet

Ce projet consiste à concevoir un entrepôt de données (Data Warehouse) avec Microsoft SQL Server et à développer un tableau de bord interactif avec Power BI.

L'objectif est d'intégrer des données provenant de systèmes CRM et ERP, de les nettoyer, de les transformer et de les structurer afin de faciliter l'analyse des performances commerciales et la prise de décision.

## Architecture du projet

Le projet repose sur une architecture Medallion composée de trois couches :

<img width="1544" height="912" alt="image" src="https://github.com/user-attachments/assets/dffe21c9-88fc-4f9f-8c7a-90140ca3c951" />


### 1. Bronze Layer – Données brutes
- Importation des données provenant des fichiers CSV CRM et ERP.
- Stockage des données brutes dans SQL Server.
- Conservation de la structure initiale des sources.

### 2. Silver Layer – Données nettoyées
- Nettoyage et standardisation des données.
- Gestion des valeurs manquantes et des doublons.
- Transformation des données.
- Validation et intégration des différentes sources.

### 3. Gold Layer – Données analytiques
- Création de vues SQL destinées à l'analyse.
- Conception d'un modèle dimensionnel (Star Schema).
- Création des tables de dimensions et de faits sous forme de vues analytiques.

## Modélisation des données

La couche Gold repose sur trois vues principales :

| Vue | Description |
|---|---|
| dim_customers | Informations relatives aux clients |
| dim_products | Informations relatives aux produits |
| fact_sales | Informations relatives aux transactions commerciales |

Cette modélisation facilite l'exploitation des données et les analyses multidimensionnelles.

<img width="1365" height="720" alt="image" src="https://github.com/user-attachments/assets/d86d7390-e5e3-4b20-8e15-fba1229a203b" />
<img width="1365" height="690" alt="image" src="https://github.com/user-attachments/assets/dc23bf45-1f75-445d-9d30-adfbbbad1f7c" />



## Tableau de bord Power BI

Un tableau de bord interactif a été développé avec Power BI afin de visualiser et d'analyser les performances commerciales.

Principaux indicateurs et analyses :
- Chiffre d'affaires total.
- Nombre de commandes.
- Quantités vendues.
- Performances des ventes.
- Produits les plus vendus.
- Analyse des clients.
- Évolution des ventes.

### Aperçu du tableau de bord

<img width="1620" height="971" alt="Tableau de bord AdventureWorks en français (1)" src="https://github.com/user-attachments/assets/b0926be1-d161-40da-afa5-93de4cf26b0d" />





## Technologies utilisées

- **Microsoft SQL Server :** stockage et gestion des données.
- **SQL / T-SQL :** ingestion, nettoyage et transformation des données.
- **SSMS :** développement et gestion des bases de données.
- **Power BI :** création de tableaux de bord interactifs.
- **DAX :** création de mesures et d'indicateurs analytiques.
- **Git & GitHub :** gestion des versions et partage du projet.

## Structure du projet

```text
sql-data-warehouse-project/
│
├── 01_datasets/
│   ├── source_crm/
│   └── source_erp/
│
├── 02_docs/
│
├── 03_scripts/
│   ├── bronze/
│   ├── silver/
│   └── gold/
│
├── 04_tests/
│
├── images/
│   └── dashboard.png
│
└── README.md
```

## Compétences développées

- Data Engineering
- Processus ETL
- Nettoyage et intégration des données
- Data Warehousing
- Architecture Medallion
- Modélisation dimensionnelle
- Star Schema
- SQL avancé
- Business Intelligence
- Visualisation des données

## Résultat du projet

Conception d'un Data Warehouse avec SQL Server intégrant des données CRM et ERP, mise en place d'une architecture Medallion, création d'un modèle dimensionnel en étoile et développement d'un tableau de bord Power BI interactif pour transformer les données commerciales en informations exploitables.

---

**Réalisé par :** Mouad Lakrim

**Formation :** Bachelor Big Data et Intelligence Artificielle
