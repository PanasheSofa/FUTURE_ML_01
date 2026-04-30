# 🛒 Sales & Demand Forecasting System
### Machine Learning Internship — Future Interns | Task 1

![Python](https://img.shields.io/badge/Python-3.12-blue?logo=python)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-ML-orange?logo=scikit-learn)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange?logo=jupyter)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen)

---

## 📌 Project Overview

This project builds a **machine learning-powered sales forecasting system** using 
historical retail data from a US Superstore (2014–2017). The system predicts future 
monthly sales and presents results in a business-friendly dashboard ready to 
support real decisions around inventory, staffing, cash flow planning, as well as avoiding overstocking and losses.

> Built as part of the **Future Interns Machine Learning Fellowship Program**
> **Intern:** Panashe Sofa | **CIN:** FIT/FEB26/ML5773

---

## 🎯 Objectives

- Clean and prepare 4 years of historical sales data
- Engineer time-based features (seasonality, lag values, rolling averages)
- Train and compare 3 machine learning models
- Evaluate model performance using MAE, RMSE, and R² metrics
- Generate a 6-month future sales forecast
- Present all insights in a professional business dashboard

---

## 📊 Key Results

| Metric | Value |
|--------|-------|
| **Best Model** | Gradient Boosting |
| **R² Score** | 0.7423 (74.2% variance explained) |
| **MAE** | $11,414 per month |
| **RMSE** | $13,085 |
| **6-Month Forecast Total** | $209,744.85 |
| **Peak Forecast Month** | March 2018 |

---

## 📈 Visualizations

### Business Dashboard
![Business Dashboard](business_dashboard.png)

### 6-Month Sales Forecast
![Sales Forecast](sales_forecast.png)

### Actual vs Predicted Sales
![Actual vs Predicted](actual_vs_predicted.png)

### Sales Breakdown — By Day, Category & Region
![Sales Breakdown](sales_breakdown.png)

### Model Performance Comparison
![Model Comparison](model_comparison.png)

### Historical Sales Trend
![Sales Trend](sales_trend.png)

---

## 🔍 Key Business Insights

### 📅 Seasonality
- **November** is the highest-revenue month ($88,115 average)
- **February** is the weakest month ($14,938 average)
- **Q4 (Oct–Dec)** drives peak retail demand — holiday season effect

### 🛒 Product Performance
- **Technology** leads with $836K total revenue
- **Furniture** follows at $742K
- **Office Supplies** at $719K — most consistent month-to-month

### 🌍 Regional Performance
- **West** leads with 31.6% of total revenue
- **East** is second at 29.5%
- **Central** and **South** represent 21.8% and 17.1% respectively

### 📆 Day-of-Week Pattern
- **Monday** and **Friday** are the strongest sales days
- **Wednesday** is consistently the weakest day

---

## 💡 How a Business Can Use This Forecast

| Business Decision | How This Forecast Helps |
|---|---|
| **Inventory Planning** | Stock up in August–September before Q4 peak |
| **Staff Scheduling** | Hire extra staff before November–December |
| **Cash Flow Management** | Budget based on projected monthly revenue |
| **Marketing Campaigns** | Run promotions in January–February to boost weak months |
| **Supplier Negotiations** | Use demand forecasts to negotiate better bulk pricing |

---

## 🗂️ Project Structure
```
FUTURE_ML_01/
│
├── data/
│   └── superstore.csv           # Source dataset
│
├── Sales_Forecasting.ipynb      # Main Jupyter Notebook
│
├── business_dashboard.png       # Full business dashboard
├── sales_forecast.png           # 6-month forecast chart
├── actual_vs_predicted.png      # Model evaluation chart
├── sales_breakdown.png          # Day/Category/Region breakdown
├── model_comparison.png         # Model performance comparison
├── sales_trend.png              # Historical trend & seasonality
│
└── README.md                    # This file
```

---

## 🛠️ Technologies Used

| Tool | Purpose |
|------|---------|
| Python 3.12 | Core programming language |
| Pandas | Data manipulation and aggregation |
| NumPy | Numerical computations |
| Scikit-learn | ML models (Ridge, Random Forest, Gradient Boosting) |
| Matplotlib | Chart and dashboard generation |
| Seaborn | Color palettes and styling |
| Jupyter Notebook | Interactive development environment |

---

## 🤖 Models Trained & Compared

### 1. Ridge Regression
A regularized linear model that prevents overfitting on small datasets.
- **R²:** 0.6988 | **MAE:** $10,875 | **RMSE:** $14,144

### 2. Random Forest
An ensemble of decision trees — robust to noise, handles non-linear patterns.
- **R²:** 0.7058 | **MAE:** $10,549 | **RMSE:** $13,979

### 3. Gradient Boosting ⭐ Best Model
Builds trees sequentially, each correcting the errors of the last.
Best at capturing seasonal patterns in retail data.
- **R²:** 0.7423 | **MAE:** $11,414 | **RMSE:** $13,085

---

## ⚙️ Feature Engineering

The following features were engineered from the raw date column:

| Feature | Description |
|---------|-------------|
| `Month` | Month number (1–12) — captures seasonality |
| `Quarter` | Quarter (1–4) — captures quarterly patterns |
| `Lag_1` | Sales from 1 month ago |
| `Lag_2` | Sales from 2 months ago |
| `Lag_3` | Sales from 3 months ago |
| `Rolling_3M` | 3-month rolling average — smooths noise |
| `Is_Q4_Peak` | Binary flag: 1 if October–December, else 0 |

---

## 📦 Dataset

**Superstore Sales Dataset**
- Source: [Kaggle — Vivek468](https://www.kaggle.com/datasets/vivek468/superstore-dataset-final)
- Records: 9,994 orders
- Period: January 2014 – December 2017
- Features: Order Date, Sales, Category, Region, Sub-Category, Profit

---

## 🚀 How to Run
```bash
# 1. Clone this repository
git clone https://github.com/PanasheSofa/FUTURE_ML_01.git

# 2. Navigate into the folder
cd FUTURE_ML_01

# 3. Install required libraries
pip install pandas numpy matplotlib seaborn scikit-learn

# 4. Launch Jupyter Notebook
jupyter notebook

# 5. Open Sales_Forecasting.ipynb and run all cells top to bottom
```

---

## 👤 Author

**Panashe Sofa**
Machine Learning Intern — Future Interns Fellowship
CIN: FIT/FEB26/ML5773
📧 [panashesofa@gmail.com] | 🔗 [https://www.linkedin.com/in/panashe-sofa-647928392/]

---

*This project was completed as part of the Future Interns ML Internship Program (Feb–Mar 2026)*
