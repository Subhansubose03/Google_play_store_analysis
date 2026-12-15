# 📱 Google Play Store Analysis (EDA with Python)

## 📌 Project Overview

The Google Play Store hosts millions of apps across categories like Games, Tools, Education, and Productivity.  
This project performs an **Exploratory Data Analysis (EDA)** on a Kaggle dataset to uncover trends in app ratings, installs, pricing, and user engagement.

### What was done:
- **Data Cleaning** → handled missing values, duplicates, and formatted columns like `Installs`, `Price`, and `Size`.  
- **Exploratory Analysis** → studied app categories, free vs paid distribution, installs, reviews, content ratings, and update frequency.  
- **Visualization** → created charts to highlight key patterns and comparisons.  

### Key Insights:
- **Games dominate** in count and installs, but **Education apps** achieve the **highest ratings**.  
- The store is **90%+ free apps**, yet **paid apps often earn slightly better ratings**.  
- **Regular updates** are linked with higher installs and better ratings.  
- Most apps target **“Everyone”**, showing the store’s broad accessibility.  

This project demonstrates data wrangling, visualization, and storytelling using **Python (pandas, matplotlib, seaborn)** to turn raw app data into actionable insights.

---

## 📂 Repository Contents
- `googleplaystore.csv` → raw dataset  
- `GPLAYSTORE_ANALYSIS.ipynb` → Jupyter notebook with full analysis  
- `INSIGHTS.md` → summarized insights in plain English  
- `README.md` → project documentation  
- `plots/` → saved charts and visualizations  

---

## 🎯 Objectives
- Clean the dataset and handle missing/duplicate values  
- Identify dominant categories and their ratings  
- Analyze installs and reviews across categories  
- Compare free vs paid apps  
- Explore content rating distribution  
- Examine app size and update frequency  
- Summarize findings into actionable insights  

---

## 📊 Visual Insights

### App Categories Distribution
![App Categories](plots/category_distribution.png)

### Free vs Paid Apps
![Free vs Paid](plots/free_vs_paid.png)

### Installs by Category
![Installs](plots/installs_by_category.png)
 

---

## 🔑 Key Insights (Highlights)
- **Games dominate** in both count and installs, but **Education apps** achieve the **highest ratings**  
- **Free apps** vastly outnumber paid apps, yet **paid apps often score slightly better ratings**  
- **Regular updates** are linked with higher installs and ratings, showing the importance of active maintenance  
- The **majority of apps target “Everyone”** as the content rating, keeping the store broadly accessible  

👉 See full details in [`INSIGHTS.md`](INSIGHTS.md).  

---

