<div align="center">
  <img src="assets/netflix_logo.png" alt="Netflix Logo" width="200"/>
  <h1>Netflix Content Analytics Dashboard</h1>
  <p>
    <strong>An interactive Power BI dashboard exploring 8,807 Netflix titles across genres, ratings, countries, and time.</strong>
  </p>
  <p>
    <img src="https://img.shields.io/badge/Tool-Power%20BI-F2C811?style=flat-square&logo=powerbi&logoColor=black"/>
    <img src="https://img.shields.io/badge/Dataset-Kaggle-20BEFF?style=flat-square&logo=kaggle&logoColor=white"/>
    <img src="https://img.shields.io/badge/Domain-Data%20Analytics-E50914?style=flat-square"/>
    <img src="https://img.shields.io/badge/Status-Complete-brightgreen?style=flat-square"/>
  </p>
</div>

---
<img width="1910" height="1077" alt="Screenshot 2026-08-01 075814" src="https://github.com/user-attachments/assets/f29f657b-af92-4a1a-bbcc-ef7c736fcbec" />

## 📌 Project Overview

This project is a **portfolio-grade Power BI dashboard** built on the publicly available **Netflix Titles** dataset from Kaggle. The dashboard transforms raw CSV data into a set of interactive, insight-rich visuals that answer key content-strategy questions:

- How large is Netflix's catalogue — and what does it contain?
- Is Netflix primarily a movie platform or a TV show platform?
- Which genres, ratings, and countries dominate the library?
- How has the catalogue grown over time?

> This dashboard demonstrates end-to-end data analytics skills: **data import → cleaning → modelling → visualisation → storytelling**.

---

## 🛠️ Tools & Technologies

| Tool | Purpose |
|------|---------|
| **Microsoft Power BI Desktop** | Data modelling, DAX measures, interactive dashboard |
| **Power Query (M Language)** | Data cleaning and transformation |
| **DAX** | Calculated measures (Total Titles, Genres, Locations) |
| **CSV (netflix_titles.csv)** | Raw data source |
| **Git & GitHub** | Version control and portfolio hosting |

---

## 📊 Dashboard Screenshots

> *(Export visuals from Power BI Desktop and place them in the `screenshots/` folder.  
> See [`screenshots/README.md`](screenshots/README.md) for step-by-step export instructions.)*

| Visual | Description |
|--------|-------------|
| `screenshots/kpi_cards.png` | 4 KPI cards — Total Titles, Ratings, Genres, Locations |
| `screenshots/genre_chart.png` | Genre by Total Titles (horizontal bar) |
| `screenshots/type_split.png` | TV Shows vs Movies (donut chart) |
| `screenshots/ratings_chart.png` | Ratings by Total Titles (bar chart) |
| `screenshots/top_countries.png` | Top 10 Countries (map / grouped bar) |
| `screenshots/release_trend.png` | Release Year Trend (line / area chart) |

---

## 💡 Key Insights

| # | Insight | Implication |
|---|---------|-------------|
| 1 | **~70% of titles are Movies** (6,131 vs 2,676 TV Shows) | Netflix is a movie-heavy platform by volume, though TV shows drive deeper engagement |
| 2 | **International Movies is the #1 genre** (~2,752 titles) | Netflix's global content strategy is clearly visible in the catalogue |
| 3 | **TV-MA is the most common rating** (~3,207 titles, 36%) | The platform is primarily adult-oriented |
| 4 | **60%+ of content rated TV-MA or TV-14** | Netflix targets teens and adults as its primary demographic |
| 5 | **US leads production** (3,690 titles), India is #2 (1,046) | Strong Bollywood presence; South Korea (#8) punches above its weight culturally |
| 6 | **Content peaked in 2018** (1,147 titles) | Aligns with Netflix's ~$12B content spend that year |
| 7 | **2020 shows a dip** (953 titles) | COVID-19 disrupted global production pipelines |

---

## 📁 Repository Structure

```
NETFLIX-_POWERBI/
│
├── 📂 dataset/
│   └── netflix_titles.csv          # Raw dataset (8,807 rows × 12 columns)
│
├── 📂 screenshots/
│   ├── kpi_cards.png               # KPI card visuals
│   ├── genre_chart.png             # Genre distribution chart
│   ├── type_split.png              # TV Shows vs Movies donut
│   ├── ratings_chart.png           # Ratings breakdown chart
│   ├── top_countries.png           # Top 10 countries chart
│   └── release_trend.png           # Release year trend chart
│
├── 📂 docs/
│   ├── data_dictionary.md          # Column-by-column data definitions
│   ├── visual_interpretation.md    # Deep-dive on each dashboard visual
│   └── project_overview.md         # Build steps, skills & interview guide
│
├── 📂 assets/
│   └── netflix_logo.png            # Netflix logo for branding
│
├── Netflix_project.pbix            # ⭐ Main Power BI dashboard file
└── README.md                       # This file
```

---

## 📋 Dataset Information

| Attribute | Value |
|-----------|-------|
| **Source** | [Kaggle — Netflix Movies and TV Shows](https://www.kaggle.com/datasets/shivamb/netflix-shows) |
| **Rows** | 8,807 |
| **Columns** | 12 |
| **Time Range** | 1925 – 2021 |
| **File** | `dataset/netflix_titles.csv` |

### Key Columns

| Column | What it contains |
|--------|-----------------|
| `type` | Movie or TV Show |
| `title` | Name of the title |
| `country` | Production country/countries |
| `release_year` | Original release year |
| `rating` | Audience maturity rating (TV-MA, PG-13, R, etc.) |
| `listed_in` | Genre tags (comma-separated, multiple per title) |
| `duration` | Runtime (minutes for movies, seasons for TV shows) |

> 📄 See [`docs/data_dictionary.md`](docs/data_dictionary.md) for complete column definitions.

---

## 🚀 Setup & Running the Dashboard

### Prerequisites
- **Power BI Desktop** (free download from [Microsoft](https://powerbi.microsoft.com/desktop/))

### Steps

1. **Clone this repository**
   ```bash
   git clone https://github.com/gaganxpreet/NETFLIX-_POWERBI.git
   cd NETFLIX-_POWERBI
   ```

2. **Open the dashboard**
   - Launch **Power BI Desktop**.
   - Open `Netflix_project.pbix`.

3. **Refresh data (if needed)**
   - Go to **Home → Refresh**.
   - If prompted for the data source path, point it to `dataset/netflix_titles.csv` in your local clone.

4. **Explore the dashboard**
   - Use **slicers** to filter by content type, genre, or year.
   - Click any chart element to **cross-filter** all other visuals.
   - Hover over bars/slices for **tooltips** with exact values.

---

## 🗣️ How to Talk About This Project (Interview Guide)

> **One-liner:** *"I built an interactive Power BI dashboard on the Netflix titles dataset to surface content strategy insights from 8,807 titles across genres, ratings, countries, and time."*

| Question | Answer |
|----------|--------|
| **What was the challenge?** | Multi-value columns (genres, countries) required splitting in Power Query before aggregation was possible. |
| **What did you learn?** | How to handle messy real-world data, build DAX measures, and design a dashboard that tells a clear story. |
| **What business decision could this support?** | A content acquisition team could identify underrepresented genres or countries and prioritise licensing deals. |
| **What would you add next?** | A time-intelligence slicer using `date_added` and a subscriber growth overlay to correlate content investment with business outcomes. |

> 📄 See [`docs/project_overview.md`](docs/project_overview.md) for the full STAR-format interview answer.  
> 📄 See [`docs/visual_interpretation.md`](docs/visual_interpretation.md) for per-visual insight breakdowns.

---

## 📄 License

This project is licensed under the **MIT License**.  
The dataset is sourced from Kaggle and is publicly available for educational and portfolio use.

---

<div align="center">
  Made with ❤️ using Power BI &nbsp;|&nbsp; <a href="https://github.com/gaganxpreet">@gaganxpreet</a>
</div>
