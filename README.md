# 🏦 Bank Loan KPI Dashboard Project

## 📊 Vue d'ensemble

Ce projet présente une analyse complète des KPI (Indicateurs Clés de Performance) pour un portefeuille de prêts bancaires. Il comprend des visualisations interactives et des analyses SQL pour suivre les performances des prêts, évaluer les risques et identifier les tendances.

## 🎯 Objectifs du projet

- Analyser les demandes de prêt et les montants financés
- Calculer les KPI mensuels (MTD) et comparer avec les périodes précédentes (PMTD)
- Identifier et classifier les bons et mauvais prêts
- Visualiser les tendances par état, durée, objectif du prêt et profil emprunteur
- Fournir un tableau de bord interactif pour la prise de décision

## 📁 Structure du projet

```
Bank Loan KPI Project/
│
├── BankLoan.pbix                    # Dashboard Power BI principal
├── Dashboard/
│   └── Bank_Loan_Dashboard.xlsx     # Dashboard Excel de référence
├── Report/                          # Captures d'écran du dashboard
│   ├── Summary.png
│   ├── Overview.png
│   └── Details.png
└── data/
    ├── financial_loan.csv           # Données sources (38,577 prêts)
    └── sql/
        └── loan_queries.sql         # Requêtes SQL pour l'analyse KPI
```

## 📸 Aperçu du Dashboard

### Page Summary - Vue d'ensemble des KPI
![Dashboard Summary](Report/Summary.png)

Cette page présente les KPI principaux avec les indicateurs de performance mensuelle (MTD) et la comparaison avec la période précédente (PMTD).

### Page Overview - Analyse détaillée
![Dashboard Overview](Report/Overview.png)

Visualisation des tendances par mois, état géographique, durée du prêt et autres dimensions clés.

### Page Details - Détails des prêts
![Dashboard Details](Report/Details.png)

Tableau détaillé permettant de filtrer et explorer les données de prêts individuels avec toutes leurs caractéristiques.

## 📈 KPI Principaux

### Métriques Globales
- **Total des demandes de prêt** : Nombre total de demandes reçues
- **Montant total financé** : Somme totale des prêts accordés
- **Montant total reçu** : Somme des paiements effectués
- **Taux d'intérêt moyen** : Moyenne pondérée des taux d'intérêt
- **DTI moyen** : Ratio Debt-to-Income moyen

### Analyse Mensuelle
- **MTD (Month-to-Date)** : Métriques du mois en cours (Décembre)
- **PMTD (Previous Month-to-Date)** : Métriques du mois précédent (Novembre)
- Comparaison MoM (Month-over-Month) pour identifier les tendances

### Classification des Prêts

#### ✅ Bons Prêts
- Statut : "Fully Paid" (Entièrement payé) ou "Current" (En cours)
- Pourcentage de bons prêts
- Montant financé et montant reçu

#### ❌ Mauvais Prêts
- Statut : "Charged Off" (Impayé)
- Pourcentage de mauvais prêts
- Montant financé et montant reçu

## 📊 Dimensions d'Analyse

Le projet permet l'analyse selon plusieurs dimensions :

- **Temporelle** : Analyse mensuelle des tendances
- **Géographique** : Répartition par état (address_state)
- **Durée du prêt** : 36 mois vs 60 mois
- **Profil emprunteur** : 
  - Ancienneté professionnelle (emp_length)
  - Type de propriété (home_ownership)
  - Revenu annuel (annual_income)
- **Objectif du prêt** : Car, credit card, debt consolidation, etc.
- **Grade de risque** : Classification A-G

## 🔧 Technologies utilisées

- **Power BI** : Visualisation interactive et tableau de bord
- **Microsoft Excel** : Dashboard de référence et analyse
- **SQL** : Extraction et transformation des données
- **CSV** : Stockage des données sources

## 📋 Données Sources

Le fichier `financial_loan.csv` contient **38,577 enregistrements** avec les champs suivants :

- `id` : Identifiant unique du prêt
- `member_id` : Identifiant du membre
- `loan_amount` : Montant du prêt
- `total_payment` : Montant total payé
- `loan_status` : Statut du prêt
- `grade` / `sub_grade` : Notation du risque
- `int_rate` : Taux d'intérêt
- `dti` : Ratio Debt-to-Income
- `annual_income` : Revenu annuel
- `emp_length` : Ancienneté professionnelle
- `home_ownership` : Type de propriété
- `purpose` : Objectif du prêt
- `term` : Durée du prêt
- `issue_date` : Date d'émission
- `verification_status` : Statut de vérification
- Et plus...

## 🚀 Comment utiliser ce projet

### Prérequis
- **Power BI Desktop** pour ouvrir le fichier `.pbix`
- **Microsoft Excel** (optionnel) pour le dashboard Excel
- **SQL Server** ou tout SGBD compatible pour exécuter les requêtes SQL

### Étapes d'utilisation

1. **Cloner le repository**
   ```bash
   git clone https://github.com/Miahi21/Bank-Loan-KPI.git
   ```

2. **Ouvrir le dashboard Power BI**
   - Ouvrir `BankLoan.pbix` avec Power BI Desktop
   - Explorer les différentes pages et visualisations

3. **Exécuter les requêtes SQL**
   - Importer `financial_loan.csv` dans votre base de données
   - Exécuter les requêtes depuis `data/sql/loan_queries.sql`

4. **Analyser le dashboard Excel**
   - Ouvrir `Dashboard/Bank_Loan_Dashboard.xlsx`
   - Utiliser les filtres pour explorer les données

## 📊 Exemples de Requêtes SQL

### Total des applications de prêt
```sql
SELECT COUNT(id) AS Total_Applications 
FROM bank_loan_data
```

### Pourcentage de bons prêts
```sql
SELECT
    (COUNT(CASE WHEN loan_status = 'Fully Paid' OR loan_status = 'Current' THEN id END) * 100.0) / 
    COUNT(id) AS Good_Loan_Percentage
FROM bank_loan_data
```

### Analyse par mois
```sql
SELECT 
    MONTH(issue_date) AS Month_Number, 
    DATENAME(MONTH, issue_date) AS Month_Name, 
    COUNT(id) AS Total_Loan_Applications,
    SUM(loan_amount) AS Total_Funded_Amount,
    SUM(total_payment) AS Total_Amount_Received
FROM bank_loan_data
GROUP BY MONTH(issue_date), DATENAME(MONTH, issue_date)
ORDER BY MONTH(issue_date)
```

## 📌 Insights Clés

Ce projet permet de répondre aux questions stratégiques suivantes :

- Quelle est la performance globale du portefeuille de prêts ?
- Quel est le taux de défaut (mauvais prêts) ?
- Quelles sont les tendances mensuelles ?
- Quels états génèrent le plus de demandes ?
- Quel est l'impact de l'ancienneté professionnelle sur les prêts ?
- Quels objectifs de prêt sont les plus populaires ?
- Comment les grades de risque affectent-ils les performances ?

