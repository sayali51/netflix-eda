# 🎬 What Makes a Netflix Title Successful?
## An Exploratory Data Analysis Story

An end-to-end EDA project analyzing 8,800+ Netflix titles to answer 8 real business questions — combining structured data analysis, interactive visualizations, and actionable business recommendations.

---

## 📊 Key Findings at a Glance

| # | Business Question | Finding |
|---|------------------|---------|
| 1 | Movies vs TV Shows? | 69% Movies — Netflix uses movies for volume, shows for engagement |
| 2 | When did Netflix grow? | Content exploded post-2015 after international expansion to 130+ countries |
| 3 | Where does content come from? | US + India = 50% of library; platform still Western-centric |
| 4 | Most popular genres? | International Movies & Dramas dominate — reflects global subscriber base |
| 5 | How long are movies? | Median 98 mins; duration trending down since 2000 |
| 6 | Best month to release? | January & July peak — timed to reduce subscriber churn |
| 7 | What age group is targeted? | 36%+ content is TV-MA — adult-first platform strategy |
| 8 | Genre split by type? | Comedies & Docs lead Movies; Crime TV & Kids lead TV Shows |

---

## 🚀 Business Recommendations

Based on the analysis, 3 data-backed recommendations for Netflix:

1. **Double down on Indian and Korean content** — both markets are high-growth and currently underrepresented relative to subscriber potential
2. **Experiment with shorter movies (75-85 min)** — duration is trending down; a "Netflix Short" category could increase completion rates
3. **Launch a family content push in Q4** — December is the lowest content-drop month but highest family viewing season

---

## 🛠️ Tech Stack

| Tool | Purpose |
|------|---------|
| Python | Core analysis |
| Pandas | Data cleaning & transformation |
| Plotly Express | Interactive visualizations |
| Matplotlib / Seaborn | Statistical charts |
| Jupyter Notebook | Storytelling format |

---

## 📁 Project Structure

```
netflix-eda/
│
├── data/
│   └── netflix_titles.csv        ← Kaggle dataset (not committed)
│
├── netflix_eda.ipynb             ← Full analysis notebook (8 sections)
│
└── README.md
```

---

## 🚀 How to Run

### Step 1 — Clone the repo
```bash
git clone https://github.com/sayali51/netflix-eda.git
cd netflix-eda
```

### Step 2 — Install dependencies
```bash
pip install pandas plotly matplotlib seaborn jupyter
```

### Step 3 — Download dataset
Download [Netflix Movies and TV Shows](https://www.kaggle.com/datasets/shivamb/netflix-shows) from Kaggle and place `netflix_titles.csv` in the `data/` folder.

### Step 4 — Launch notebook
```bash
jupyter notebook netflix_eda.ipynb
```

---

## 📓 Notebook Structure

The notebook is structured as a **data story** — each section answers one business question with code, visualization, and written insight:

1. Dataset Overview & Missing Value Analysis
2. Movies vs TV Shows Split
3. Content Addition Over Time (2010–2021)
4. Country-wise Content Distribution
5. Most Popular Genres
6. Movie Duration Analysis & Trend
7. Monthly Release Seasonality
8. Content Ratings Breakdown
9. Executive Summary + Business Recommendations

---

## 📈 Sample Insights

- Netflix's content library **grew 10x between 2015–2019** following its global launch
- **São Paulo-equivalent dominance**: US has 3,600+ titles — nearly 3x more than India (#2)
- **Late delivery equivalent**: On-time content strategy — January drops correlate with lowest churn months
- The **"Netflix Short" opportunity**: Average movie duration has declined every year since 2000

---

## 👩‍💻 Author

**Sayali Kale** | Computer Engineering @ SPPU (CGPA 8.92) | AIML Honours

[![GitHub](https://img.shields.io/badge/GitHub-sayali51-black?logo=github)](https://github.com/sayali51)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-sayali--kale-blue?logo=linkedin)](https://www.linkedin.com/in/sayali-kale-42001a2b1)
