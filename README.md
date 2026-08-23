# 🛒 Customer Shopping Behavior Data Analytics Project

An end-to-end industry-level data analytics portfolio project analyzing retail customer shopping patterns, spending drivers, and customer segmentation using **Python**, **PostgreSQL**, and **Power BI**.

---

## 📌 Project Overview
The objective of this project is to analyze a retail customer dataset to understand shopping behavior, evaluate demographic spending trends, assess discount dependency, and provide actionable business recommendations to optimize revenue and customer retention.

---

## 🛠️ Tech Stack & Tools
* **Python (Pandas, NumPy, SQLAlchemy):** Data cleaning, missing value imputation, and feature engineering.
* **PostgreSQL (pgAdmin 4):** Database ingestion, schema management, and complex SQL querying (CTEs, Window Functions).
* **Power BI:** Data modeling, custom DAX measures, dynamic slicers, and interactive dashboard design.
* **Gamma AI:** Executive presentation generation for stakeholder reporting.
* **Git & GitHub:** Version control and public repository documentation.

---

## ⚙️ Workflow & Implementation

### 1. Data Cleaning & Feature Engineering (Python)
* Performed Exploratory Data Analysis (EDA) on raw customer records using **Pandas**.
* Handled missing review ratings through **category-wise median imputation** to preserve natural categorical variance.
* Standardized all column names into `snake_case` format for SQL compatibility.
* Engineered features:
  * `age_group`: Segmented ages into cohorts (*Young Adult, Adult, Middle-aged, Senior*) using quantile binning.
  * `purchase_frequency_days`: Mapped textual purchase frequencies into continuous numerical days.
  * Removed redundant columns like `promo_code_used`.

### 2. Advanced SQL Analysis (PostgreSQL)
* Loaded cleaned datasets into PostgreSQL via `SQLAlchemy`.
* Solved critical business problems using advanced SQL logic:
  * **Demographic Revenue Split:** Calculated total revenue contributions across genders and age groups.
  * **Discount Sensitivity:** Identified customers spending above average while utilizing promotional discounts.
  * **Customer Segmentation:** Used **Common Table Expressions (CTEs)** and `CASE` statements to group buyers into *New*, *Returning*, and *Loyal* tiers.
  * **Product Ranking:** Applied Window Functions (`ROW_NUMBER() OVER (PARTITION BY category)`) to find the top 3 best-selling items per category.
  * **Subscription Analysis:** Evaluated repeat purchaser conversion rates for subscription programs.

### 3. Interactive Power BI Dashboard
* Connected live PostgreSQL database tables into **Power BI Desktop**.
* Created DAX measures for core KPIs:
  * *Total Customers*, *Average Purchase Amount ($)*, and *Average Review Rating*.
* Built visual components:
  * **KPI Cards:** High-level summary metrics.
  * **Donut Chart:** Customer split by subscription status.
  * **Clustered Bar/Column Charts:** Revenue and sales volume by Category and Age Group.
  * **Interactive Slicers:** Dynamic filters for Gender, Category, Subscription Status, and Shipping Type.

---

## 📊 Key Insights & Business Recommendations
* **Top Spenders:** Young adults and middle-aged demographics generate the highest cumulative sales volume.
* **Subscription Gap:** Over **70% of loyal repeat buyers** are not enrolled in the subscription model—signaling a strong opportunity to revamp loyalty perks.
* **Shipping Preference:** Customers opting for **Express Shipping** hold a higher average purchase value, suggesting bundled fast-shipping promotions can boost basket size.
* **Discount Impact:** High-value customers still purchase heavily with discounts; targeted rather than store-wide discounts can protect margins.

---

## 📂 Project Structure
```text
├── data/
│   └── customer_shopping_behavior.csv    # Raw & cleaned datasets
├── notebooks/
│   └── customer_behavior_eda.ipynb      # Python data preprocessing & feature engineering
├── sql/
│   └── business_queries.sql             # PostgreSQL analytical queries
├── dashboard/
│   └── customer_behavior_dashboard.pbix # Power BI report file
└── README.md                            # Project documentation
