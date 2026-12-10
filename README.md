# Superstore Sales Dashboard (Tableau)

An interactive Tableau dashboard analyzing sales, profit, and regional performance using the Superstore sample dataset.

🔗 **Live Dashboard:** [View on Tableau Public](https://public.tableau.com/app/profile/doreen.wathimu/viz/learn-wb-07-22-25-DW/SuperStoreSalesDashboard)

[![Tableau](https://img.shields.io/badge/Tableau-View%20Live%20Dashboard-E97627?style=for-the-badge&logo=tableau&logoColor=white)](https://public.tableau.com/app/profile/doreen.wathimu/viz/learn-wb-07-22-25-DW/SuperStoreSalesDashboard)

---

## 📊 Overview

The dashboard combines three linked visualizations built from the Orders and People tables in the Superstore dataset:

| Visualization | Type | What It Shows |
|---|---|---|
| **Profits by Sub-Category** | Bar chart | Profit performance ranked across product sub-categories, with values labeled in thousands |
| **Sales by Regional Manager** | Symbol map | Sales volume by postal code, sized by sales and colored by regional manager/region, with profit shown on hover |
| **Quarterly Sales by Region** | Time series line chart | Sales trends by quarter, broken out by regional manager/region, with profit shown on hover |

## 🔗 Interactivity

All three views are cross-filtered using Tableau's Actions panel, so selecting a value in one view updates the other two:

- Selecting a **Sub-Category** filters the map and time series
- Selecting a **Regional Manager** filters by sub-category and quarter
- Selecting a **Quarter** filters by manager and sub-category

## 💡 Key insights

Reproduced and checked in Python in [`notebooks/superstore_insights.ipynb`](notebooks/superstore_insights.ipynb):

- **$2.30M sales and $286K profit (12.5% margin)** over 2014–2017
- **Tables (−$17.7K), Bookcases (−$3.5K) and Supplies (−$1.2K) lose money.** Copiers, Phones and Accessories earn the most.
- **The West (Anna Andreadi) and the East (Chuck Magee) bring in 61% of sales.** The Central region has the weakest margin (8%).
- **Discounts above 20% turn order lines loss-making** (average −$78 to −$107 per line), and Tables and Bookcases are the most heavily discounted.
- **Q4 brings in 38% of annual sales**, so the trend lines rise every autumn.

![Profit by sub-category](images/profit_by_subcategory.png)

## 🛠️ Built With

- Tableau Public
- Superstore Sales sample dataset (Orders + People tables), included as [`data/superstore.xls`](data/superstore.xls)
- Python (pandas, matplotlib) for the companion notebook

## 📁 Dataset

The Superstore Sales dataset can be downloaded directly from [Tableau Public's sample data page](https://public.tableau.com/app/learn/sample-data?qt-overview_resources=1#qt-overview_resources).

---

<p align="center"><i>Part of Doreen Wathimu Gitari's data analytics portfolio</i></p>
