# Data Dictionary — `netflix_titles.csv`

> **Dataset Size:** 8,807 rows × 12 columns  
> **Source:** [Kaggle – Netflix Movies and TV Shows](https://www.kaggle.com/datasets/shivamb/netflix-shows)

---

## Column Descriptions

| # | Column | Data Type | Description | Example |
|---|--------|-----------|-------------|---------|
| 1 | `show_id` | String | Unique identifier for each title. Not used in visualisation; serves as a primary key. | `s1`, `s2` |
| 2 | `type` | String | Content type — either **Movie** or **TV Show**. This is the primary split used in the TV Shows vs Movies visual. | `Movie` |
| 3 | `title` | String | Name of the movie or TV show. | `Squid Game` |
| 4 | `director` | String | Name(s) of the director(s). Can be blank for TV shows. | `Bong Joon-ho` |
| 5 | `cast` | String | Comma-separated list of main cast members. | `Idris Elba, Kate Winslet` |
| 6 | `country` | String | Country/countries where the title was produced. Multiple countries are comma-separated. Used in the Top Countries visual. | `United States, India` |
| 7 | `date_added` | String | Date the title was added to Netflix (formatted as `Month DD, YYYY`). | `September 25, 2021` |
| 8 | `release_year` | Integer | The year the title was originally released (not necessarily when added to Netflix). Used in the Release Year Trend chart. Range: **1925 – 2021**. | `2020` |
| 9 | `rating` | String | Audience maturity rating (e.g., TV-MA, PG-13, R). Used in the Ratings by Total Titles visual. **17 unique ratings** exist in the dataset, including a few data-quality anomalies (durations listed as ratings). | `TV-MA` |
| 10 | `duration` | String | Runtime for movies (in minutes) or number of seasons for TV shows. | `90 min` / `2 Seasons` |
| 11 | `listed_in` | String | Comma-separated genre/category tags assigned to the title. A single title can belong to multiple genres. **42 unique genre tags** exist. Used in the Genre by Total Titles visual. | `Dramas, International Movies` |
| 12 | `description` | String | Short synopsis or plot summary of the title. | `"As her father nears..."` |

---

## Derived / Calculated Fields (created in Power BI)

These columns do not exist in the raw CSV but are typically created inside Power BI using DAX or Power Query:

| Calculated Column / Measure | How it is derived | Purpose |
|-----------------------------|-------------------|---------|
| **Total Titles** | `COUNT(show_id)` | KPI card — total count of all titles |
| **Total Ratings** | `DISTINCTCOUNT(rating)` | KPI card — unique rating categories |
| **Total Genres** | Distinct count after splitting `listed_in` by comma | KPI card — unique genre labels |
| **Locations** | Distinct count after splitting `country` by comma | KPI card — countries represented |
| **Genre (split)** | Each genre tag extracted from `listed_in` | Used in the Genre bar chart |
| **Country (split)** | Each country extracted from `country` | Used in the Top Countries chart |

---

## Data Quality Notes

- The `country` and `cast` columns have **missing values** for a portion of rows.
- The `rating` column contains 3 rows where a duration value (`74 min`, `84 min`, `66 min`) appears instead of a proper rating — these are data-entry errors in the source dataset.
- `date_added` is stored as a string and needs to be converted to a date type in Power BI for time-intelligence functions.
- `listed_in` stores multiple genres as a single comma-separated string; splitting it is required for genre-level analysis.
