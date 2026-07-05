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

## 🛠️ Built With

- Tableau Public
- Superstore Sales sample dataset (Orders + People tables)

## 📁 Dataset

The Superstore Sales dataset can be downloaded directly from [Tableau Public's sample data page](https://public.tableau.com/app/learn/sample-data?qt-overview_resources=1#qt-overview_resources).

---

<p align="center"><i>Part of Doreen Wathimu Gitari's data analytics portfolio</i></p>
