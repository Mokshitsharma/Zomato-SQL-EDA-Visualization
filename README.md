<!-- readme-refresh 2026-11 -->
<div align="center">

# 🍽️ Zomato SQL Analysis

**SQL and Python EDA of Zomato's global restaurant dataset**

<img src="https://img.shields.io/badge/SQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white" alt="SQL" /> <img src="https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white" alt="SQLite" /> <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python" /> <img src="https://img.shields.io/badge/pandas-150458?style=for-the-badge&logo=pandas&logoColor=white" alt="pandas" /> <img src="https://img.shields.io/badge/Seaborn-4C72B0?style=for-the-badge" alt="Seaborn" />

</div>

## Problem statement

Restaurant owners and food-delivery teams want to know which cities and cuisines do well, how price relates
to rating, and whether online delivery and table booking actually help.

## ✨ Highlights

- About 9,500 restaurants in 15 countries
- Joins, CTEs and window functions in SQLite
- City rankings, cuisine trends, delivery impact and cost benchmarks

<!-- body -->
## Overview
SQL-based exploratory data analysis on Zomato restaurant dataset using Joins, CTEs, and Window Functions.  
Visual insights created with Python (Pandas, Seaborn, Matplotlib).

## Objectives
- Explore city-wise and cuisine-wise trends
- Analyze rating and cost patterns
- Compare online delivery & table booking effects

## Tools
- SQLite + SQL
- Python, Pandas, Seaborn, Matplotlib
- VS Code + Jupyter Notebook

## Sample Visuals
![Ratings with and without online delivery](online_delivery_rating.png)
![Average cost by country](country_cost.png)

## Architecture

```
zomato.csv -> SQLite (zomato.db) -> SQL queries (joins, CTEs, window functions) in main.ipynb
  -> pandas -> Seaborn / Matplotlib charts (PNG)
```

## Setup

```bash
pip install -r requirements.txt jupyter
jupyter notebook main.ipynb
```

## Results

- City rankings, cuisine trends and rating/cost patterns across about 9,500 restaurants in 15 countries.
- Charts comparing average cost by country and ratings with and without online delivery.

## Limitations and future work

- The dataset is a public snapshot, not live data.
- Add a Power BI or Streamlit dashboard on top of the SQL views.


---

<div align="center"><sub>Built by <a href="https://github.com/Mokshitsharma">Mokshit Sharma</a> · <a href="https://mokshitsharma27.vercel.app/">Portfolio</a> · <a href="https://www.linkedin.com/in/mokshit-sharma-75b5ab305">LinkedIn</a></sub></div>

<!-- 8-layer -->
