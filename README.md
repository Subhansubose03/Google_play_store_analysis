<div align="center">

# 📱 Google Play Store — Category-Wise App Analysis

### Exploratory Data Analysis of 8,892 Android apps: what dominates, what gets downloaded, and what gets rated well

![Python](https://img.shields.io/badge/Python-3.8%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Cleaning-150458?style=for-the-badge&logo=pandas&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-Visualization-11557C?style=for-the-badge&logo=plotly&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?style=for-the-badge&logo=jupyter&logoColor=white)
![Status](https://img.shields.io/badge/Status-Completed-success?style=for-the-badge)

</div>

---

## 📑 Table of Contents

- [Project Overview](#-project-overview)
- [Key Highlights](#-key-highlights)
- [Dataset](#-dataset)
- [Tools & Technologies](#-tools--technologies)
- [Data Cleaning](#-data-cleaning)
- [Analysis & Visualizations](#-analysis--visualizations)
- [Key Insights](#-key-insights)
- [Project Structure](#-project-structure)
- [How to Run](#-how-to-run)
- [Future Improvements](#-future-improvements)
- [Author](#-author)

---

## 🎯 Project Overview

The Google Play Store hosts millions of apps across dozens of categories. For developers, product teams and marketers, the practical questions are: **which categories are crowded, which attract the most users, and which keep users happy?**

This project cleans the public Google Play Store dataset and answers **10 business questions** using Pandas and Matplotlib, with each question backed by a visualization and a short takeaway.

**Questions answered**

1. Which app categories dominate the Play Store?
2. Which categories have the highest average ratings?
3. Is there a relationship between the number of reviews and the rating?
4. Which categories attract the most installs?
5. Do paid apps get better ratings than free apps?
6. Which price ranges are most common for paid apps?
7. How does app size relate to installs?
8. Which content rating is most common?
9. Which genres are the most popular by installs?
10. How has app publishing/updating activity evolved over time?

---

## ✨ Key Highlights

| | |
|---|---|
| 🧹 **Cleaned dataset** | 8,892 apps · 0 null values · 0 duplicates |
| 🏆 **Most crowded category** | `FAMILY` (1,718 apps) |
| 📥 **Most installed category** | `GAME` (~31.5 billion installs) |
| ⭐ **Highest rated category** | `EVENTS` (avg. 4.44) |
| 💲 **Free vs Paid rating** | Free **4.18** vs Paid **4.26** |
| 👨‍👩‍👧 **Most common content rating** | `Everyone` (7,095 apps, ≈ 80%) |

---

## 📂 Dataset

- **Source:** Google Play Store Apps dataset (`googleplaystore.csv`), publicly available on Kaggle
- **Key columns used:** `App`, `Category`, `Rating`, `Reviews`, `Size`, `Installs`, `Type`, `Price`, `Content Rating`, `Genres`, `Last Updated`, `Current Ver`, `Android Ver`
- **After cleaning:** 8,892 rows

> 📌 The raw CSV is not included in this repository. Download it from Kaggle and place it next to the notebook (see [How to Run](#-how-to-run)).

---

## 🛠 Tools & Technologies

| Purpose | Tool |
|---|---|
| Language | Python |
| Data manipulation | Pandas |
| Visualization | Matplotlib |
| Environment | Jupyter Notebook |

---

## 🧹 Data Cleaning

The raw data had missing values, text-formatted numbers and duplicates. The following steps were applied:

| Step | Action |
|:---:|---|
| 1 | Dropped rows with missing `App`, `Category`, `Rating`, `Reviews` or `Installs` |
| 2 | Converted `Reviews` to a numeric type |
| 3 | Cleaned `Installs` by removing `+` and `,`, then converted to numeric |
| 4 | Cleaned `Price` by removing `$`, then converted to numeric |
| 5 | Filled missing `Current Ver` and `Android Ver` with `"Varies with device"` |
| 6 | Dropped any rows still missing numeric values |
| 7 | Removed duplicate rows |
| 8 | Reset the index |
| 9 | Final validation: **0 nulls, 0 duplicates, 8,892 rows remaining** |

```python
df = df.dropna(subset=["App", "Category", "Rating", "Reviews", "Installs"])
df["Reviews"] = pd.to_numeric(df["Reviews"], errors="coerce")
df["Installs"] = (df["Installs"].astype(str)
                  .str.replace("+", "", regex=False)
                  .str.replace(",", "", regex=False))
df["Installs"] = pd.to_numeric(df["Installs"], errors="coerce")
df["Price"] = pd.to_numeric(df["Price"].astype(str).str.replace("$", "", regex=False),
                            errors="coerce")
df = df.drop_duplicates().reset_index(drop=True)
```

---

## 📊 Analysis & Visualizations

### 1️⃣ Which app categories dominate the Play Store?

<p align="center">
  <img src="images/01_top_categories_by_count.png" alt="Top 10 App Categories by Count" width="600">
</p>

| Rank | Category | Apps |
|:---:|---|---:|
| 1 | FAMILY | 1,718 |
| 2 | GAME | 1,074 |
| 3 | TOOLS | 734 |
| 4 | PRODUCTIVITY | 334 |
| 5 | FINANCE | 317 |
| 6 | PERSONALIZATION | 310 |
| 7 | COMMUNICATION | 307 |
| 8 | LIFESTYLE | 305 |
| 9 | PHOTOGRAPHY | 304 |
| 10 | MEDICAL | 302 |

**Takeaway:** `FAMILY`, `GAME` and `TOOLS` together make up a large share of the store. After the top three, the counts drop sharply and the remaining categories are close to each other.

---

### 2️⃣ Which categories have the highest average ratings?

<p align="center">
  <img src="images/02_top_categories_by_rating.png" alt="Top 10 Categories by Average Rating" width="600">
</p>

| Rank | Category | Avg. Rating |
|:---:|---|:---:|
| 1 | EVENTS | 4.44 |
| 2 | EDUCATION | 4.38 |
| 3 | ART_AND_DESIGN | 4.36 |
| 4 | BOOKS_AND_REFERENCE | 4.35 |
| 5 | PERSONALIZATION | 4.33 |
| 6 | PARENTING | 4.30 |
| 7 | GAME | 4.28 |
| 8 | BEAUTY | 4.28 |
| 9 | HEALTH_AND_FITNESS | 4.26 |
| 10 | SOCIAL | 4.25 |

**Takeaway:** Ratings are tightly clustered between 4.25 and 4.44, so the gaps between categories are small. `EVENTS` and `EDUCATION` lead.

---

### 3️⃣ Relationship between Reviews and Ratings

<p align="center">
  <img src="images/03_reviews_vs_ratings.png" alt="Relationship between Reviews and Ratings" width="600">
</p>

**Takeaway:** (Reviews are on a log scale.) Apps with very few reviews show the widest spread of ratings, including many extreme scores of 1.0 and 5.0. As review counts grow, ratings concentrate in the roughly 4.0–4.8 band, and very low ratings become rare among heavily reviewed apps.

---

### 4️⃣ Which categories attract the most installs?

<p align="center">
  <img src="images/04_top_categories_by_installs.png" alt="Top 10 Categories by Total Installs" width="600">
</p>

| Rank | Category | Total Installs |
|:---:|---|---:|
| 1 | GAME | 31.5 B |
| 2 | COMMUNICATION | 24.2 B |
| 3 | SOCIAL | 12.5 B |
| 4 | PRODUCTIVITY | 12.5 B |
| 5 | TOOLS | 11.5 B |
| 6 | FAMILY | 10.0 B |
| 7 | PHOTOGRAPHY | 9.7 B |
| 8 | TRAVEL_AND_LOCAL | 6.4 B |
| 9 | VIDEO_PLAYERS | 6.2 B |
| 10 | NEWS_AND_MAGAZINES | 5.4 B |

**Takeaway:** `GAME` leads in total installs. `FAMILY` has the most apps but ranks 6th in installs, while `COMMUNICATION` and `SOCIAL` rank high despite having fewer apps.

---

### 5️⃣ Do paid apps get better ratings than free apps?

<p align="center">
  <img src="images/05_free_vs_paid_ratings.png" alt="Average Rating - Free vs Paid Apps" width="400">
</p>

| Type | Avg. Rating |
|---|:---:|
| Free | 4.18 |
| Paid | 4.26 |

**Takeaway:** Paid apps are rated slightly higher on average (+0.08). Users who pay may have clearer expectations, or paid apps may simply be a smaller, more selective group.

---

### 6️⃣ Which price ranges are most common for paid apps?

<p align="center">
  <img src="images/06_paid_app_price_distribution.png" alt="Distribution of Paid App Prices" width="600">
</p>

**Takeaway:** Paid-app pricing is heavily skewed toward the low end. The large majority of paid apps sit in the lowest price bin (roughly under $14), with only a handful priced higher.

---

### 7️⃣ How does app size impact installs?

<p align="center">
  <img src="images/07_app_size_vs_installs.png" alt="App Size vs Installs" width="600">
</p>

**Takeaway:** (Installs are on a log scale.) There is no clear linear relationship between size and installs, and apps of many sizes reach high install counts. Note that apps listed as `"Varies with device"` were set to size 0 for this plot, which creates a vertical column at the left edge.

---

### 8️⃣ What content rating is most common?

<p align="center">
  <img src="images/08_content_rating_distribution.png" alt="Distribution of Content Ratings" width="450">
</p>

| Content Rating | Apps |
|---|---:|
| Everyone | 7,095 |
| Teen | 1,022 |
| Mature 17+ | 411 |
| Everyone 10+ | 360 |
| Adults only 18+ | 3 |
| Unrated | 1 |

**Takeaway:** About **80%** of apps are rated `Everyone`, so the store is overwhelmingly geared towards a general audience.

---

### 9️⃣ Which genres are most popular by installs?

<p align="center">
  <img src="images/09_top_genres_by_installs.png" alt="Top 10 Genres by Installs" width="600">
</p>

| Rank | Genre | Total Installs |
|:---:|---|---:|
| 1 | Communication | 24.2 B |
| 2 | Social | 12.5 B |
| 3 | Productivity | 12.5 B |
| 4 | Tools | 11.4 B |
| 5 | Photography | 9.7 B |
| 6 | Arcade | 9.7 B |
| 7 | Casual | 8.7 B |
| 8 | Action | 8.3 B |
| 9 | Travel & Local | 6.4 B |
| 10 | Video Players & Editors | 6.2 B |

**Takeaway:** At the genre level, `GAME` is split into several sub-genres (Arcade, Casual, Action), which is why `Communication` tops this list even though `GAME` tops the category view.

---

### 🔟 How has app publishing evolved over time?

<p align="center">
  <img src="images/10_apps_updated_per_year.png" alt="Number of Apps Updated per Year" width="600">
</p>

| Year | Apps Updated |
|:---:|---:|
| 2014 | 185 |
| 2015 | 383 |
| 2016 | 638 |
| 2017 | 1,458 |
| 2018 | 6,099 |

**Takeaway:** The number of apps by last-updated year climbs every year, with a sharp jump in 2018. Since this uses the `Last Updated` field, it reflects each app's most recent update, so it favours recent years and is not a true count of new releases.

---

## 💡 Key Insights

1. **Crowded ≠ popular.** `FAMILY` has the most apps but only ranks 6th in installs; `GAME` and `COMMUNICATION` capture far more downloads.
2. **Ratings are consistently high.** Top categories sit between 4.25 and 4.44, so rating alone does not separate categories strongly.
3. **Review volume stabilises ratings.** Apps with many reviews cluster around 4.0–4.8, while low-review apps show extreme ratings.
4. **Paid apps rate slightly higher** (4.26 vs 4.18), and paid pricing is concentrated at the low end.
5. **App size is not a strong driver of installs.**
6. **Most apps target a general audience:** ~80% are rated `Everyone`.
7. **Activity is concentrated in recent years,** with a large spike in 2018.

---

## 🗂 Project Structure

```
google-play-store-analysis/
│
├── 📓 GPLAYSTORE_ANALYSIS.ipynb     # Full analysis notebook
├── 📄 README.md                     # Project documentation
├── 📄 requirements.txt              # Python dependencies
│
└── 📁 images/                       # All visualizations used in this README
    ├── 01_top_categories_by_count.png
    ├── 02_top_categories_by_rating.png
    ├── 03_reviews_vs_ratings.png
    ├── 04_top_categories_by_installs.png
    ├── 05_free_vs_paid_ratings.png
    ├── 06_paid_app_price_distribution.png
    ├── 07_app_size_vs_installs.png
    ├── 08_content_rating_distribution.png
    ├── 09_top_genres_by_installs.png
    └── 10_apps_updated_per_year.png
```

---

## 🚀 How to Run

**1. Clone the repository**

```bash
git clone https://github.com/Subhansubose03/google-play-store-analysis.git
cd google-play-store-analysis
```

**2. Install dependencies**

```bash
pip install -r requirements.txt
```

**3. Add the dataset**

Download `googleplaystore.csv` from Kaggle and place it in the project root (same folder as the notebook).

**4. Launch the notebook**

```bash
jupyter notebook GPLAYSTORE_ANALYSIS.ipynb
```

---

## 🔭 Future Improvements

- Add an interactive dashboard in **Power BI** or **Plotly**
- Analyse the **user reviews** dataset with sentiment analysis
- Build a model to **predict app rating or installs**
- Add statistical tests (e.g. t-test for free vs paid ratings)
- Handle the `Size` column more carefully instead of replacing `"Varies with device"` with 0

---

## 👤 Author

**Subhansu Bose**
BSc in Data Science · Aspiring Data Analyst

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/subhansu-bose-576872246/)
[![GitHub](https://img.shields.io/badge/GitHub-Follow-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Subhansubose03)

---

<div align="center">

⭐ If you found this project useful, consider giving it a star!

</div>
