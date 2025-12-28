# Day 18 — Exploratory Data Analysis (EDA)

## 📌 Project Overview
This project focuses on Exploratory Data Analysis (EDA) using a synthetic employee dataset.
The goal is to understand data distributions, identify outliers, and explore relationships
between key variables before any modeling.

## 📊 Dataset
**employee_data_day18.csv**

**Columns:**
- employee_id
- age
- experience
- department
- education_level
- salary
- performance_score

## 🔍 EDA Tasks Performed
- Dataset overview (`shape`, `info`, `describe`)
- Univariate analysis (salary distribution, department counts)
- Bivariate analysis (experience vs salary, department vs salary)
- Identification of outliers and data imbalance

## 🧠 Key Insights
- Salary distribution is right-skewed with a few high-value outliers.
- Experience shows a positive relationship with salary, though variability exists.
- Engineering and Finance departments show the highest salary ranges and outliers.
- Sales, Marketing, and HR have more compact salary distributions.

## 🛠 Tools Used
- Python
- Pandas
- Matplotlib
- Seaborn

## 🚀 Next Steps
- Advanced EDA (pairplots, grouped analysis)
- Feature engineering
- Predictive modeling

## 🔬 Day 19 — Advanced EDA Extensions
- Pairwise relationship analysis
- Correlation heatmap
- Grouped salary statistics by department and education
- Segmented visualizations using hue
- Deeper insight generation for feature selection
