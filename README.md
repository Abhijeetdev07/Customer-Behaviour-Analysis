# Customer Shopping Behavior Analysis

An end-to-end data analytics project analyzing customer shopping patterns, demographics, subscription behavior, and revenue drivers using **Python**, **SQL**, and **Power BI**.

## Dashboard Preview

![Customer Behaviour Dashboard](dashboard_images.png)

## Key Metrics
- **Total Revenue:** $233K
- **Total Purchasers:** 3,900
- **Average Purchase Amount:** $59.76
- **Average Review Rating:** 3.75
- **Average Customer Age:** 44.07
- **Total Subscribers:** 1,053 (27%)

## Project Structure
- `customer_shopping_behavior.csv` — Raw dataset (3,900 rows, 18 columns).
- `cussales analysis.ipynb` — Data cleaning, exploratory data analysis, and feature engineering (`age_group`, `age_group_2`, `purchase_frequency_days`, category-median rating imputation, and removal of redundant `promo_code_used`).
- `consumer_data_clean.csv` — Cleaned dataset exported for SQL and BI analysis (3,900 rows, 20 columns).
- `business_q.sql` — SQL queries answering 10 business questions (revenue by gender and age group, discount impact, top-rated products, shipping comparison, subscription behavior, and customer segmentation).
- `customer_behaviour_analysis.pbix` — Interactive Power BI dashboard with filters for gender, payment method, shipping type, category, purchase frequency, and discount status.
- `dashboard_images.png` — Exported snapshot of the Power BI dashboard.

## Workflow Summary
1. **Data Cleaning & Feature Engineering (Python):** Loaded raw CSV data, imputed missing review ratings using category medians, standardized column names, engineered age groups and purchase frequency in days, and exported `consumer_data_clean.csv`.
2. **Business Analysis (SQL):** Queried the cleaned table in `customer_shoping_behaviour` to evaluate revenue trends, repeat-buyer loyalty, top products per category, and subscriber spending.
3. **Visualization (Power BI):** Built an interactive dashboard (`customer_behaviour_analysis.pbix`) highlighting KPIs, top products, top locations by revenue, category performance, and age/subscription breakdowns.
