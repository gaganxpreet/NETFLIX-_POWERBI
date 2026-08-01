# Project Overview — Netflix Power BI Dashboard

## What Is This Project?

This project is a **data analytics portfolio piece** built using **Microsoft Power BI**. It takes the publicly available Netflix Titles dataset (8,807 rows) and transforms it into an interactive, visual dashboard that tells the story of Netflix's global content library.

The goal is to answer key business questions:
- How big is Netflix's content catalogue?
- What types of content dominate — movies or TV shows?
- Which genres are most represented?
- Who is the target audience based on ratings?
- Which countries produce the most Netflix content?
- How has the catalogue grown over time?

---

## What Skills Does This Project Demonstrate?

| Skill | How it's shown |
|-------|----------------|
| **Data Wrangling** | Handling missing values, splitting multi-value columns (genres, countries), fixing data-type issues |
| **DAX / Measures** | Creating calculated measures (Total Titles, Total Genres, Locations) |
| **Dashboard Design** | Arranging KPI cards, charts, and slicers into a clear, readable layout |
| **Data Storytelling** | Turning raw numbers into a business narrative |
| **Domain Knowledge** | Interpreting content strategy signals from the data |

---

## How Was the Dashboard Built?

### Step 1 — Import Data
- Load `netflix_titles.csv` into Power BI Desktop using **Get Data → CSV**.

### Step 2 — Data Transformation (Power Query)
- Convert `date_added` from string to Date type.
- Split `listed_in` (genres) and `country` columns by comma to create separate rows for genre-level and country-level analysis.
- Remove or flag bad rating values (`74 min`, `84 min`, `66 min`).
- Fill or filter nulls in `director` and `country`.

### Step 3 — Data Modelling
- Create calculated measures:
  - `Total Titles = COUNT([show_id])`
  - `Total Ratings = DISTINCTCOUNT([rating])`
  - `Total Genres = DISTINCTCOUNT([listed_in_split])` *(after splitting)*
  - `Locations = DISTINCTCOUNT([country_split])` *(after splitting)*

### Step 4 — Visualisations
- **KPI Cards** — 4 cards across the top row for quick metrics.
- **Horizontal Bar Chart** — Genre distribution (Genre by Total Titles).
- **Donut / Pie Chart** — TV Shows vs Movies split.
- **Bar Chart** — Ratings by Total Titles.
- **Map / Grouped Bar** — Top 10 Countries by Movies and TV Shows.
- **Line / Area Chart** — Release Year Trend.

### Step 5 — Interactivity
- Add **slicers** for Type (Movie / TV Show), Year, and Genre.
- All visuals cross-filter each other by default.

---

## How to Describe This Project in an Interview

### One-Sentence Summary
> "I built an interactive Power BI dashboard on the Netflix titles dataset to analyse 8,807 titles across genres, ratings, and countries, and surface content strategy insights."

### STAR Format

**Situation:**  
I wanted to build a portfolio project that showcases end-to-end data analytics skills using a real-world dataset.

**Task:**  
Design a professional, interactive dashboard in Power BI that visualises Netflix's content library and helps answer strategic business questions.

**Action:**  
- Imported and cleaned the Netflix CSV dataset (8,807 rows, 12 columns).
- Handled multi-value columns (genres, countries) by splitting them for proper aggregation.
- Built KPI cards, bar charts, a donut chart, a map, and a line chart.
- Connected all visuals with cross-filtering slicers.

**Result:**  
A polished, interactive dashboard that reveals:
- Netflix's catalogue is ~70% movies by volume.
- TV-MA is the most common rating, confirming an adult-first strategy.
- International content is the #1 genre category.
- Content production peaked in 2018 and was impacted by COVID in 2020.

### Follow-up Questions You May Get

**Q: What was the biggest challenge?**  
> "The genre and country columns stored multiple values as comma-separated strings, which required splitting them into separate rows in Power Query before any accurate count or ranking could happen."

**Q: What would you add next?**  
> "I would add a time-intelligence slicer using `date_added` to track when titles were added to Netflix (not just when they were released), and a subscriber growth overlay from public Netflix financials to correlate content investment with subscriber growth."

**Q: What business decision could this dashboard support?**  
> "A content acquisition team could use this dashboard to identify underrepresented genres or countries and prioritise licensing deals. For example, if South Korea produces globally viral content but has relatively few titles, that signals an investment opportunity."

---

## Key Takeaways

1. Netflix is a **movie-heavy platform by count**, but **TV shows drive engagement**.
2. **International content is the dominant genre** — Netflix's globalisation strategy is visible in the data.
3. The platform is **adult-focused** — 60%+ of content is rated TV-MA or TV-14.
4. **The US leads** in content production, but **India, South Korea, and Europe** are significant and growing contributors.
5. **2018 was peak content year** — after that, growth moderated (and COVID impacted 2020).
