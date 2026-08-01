# Dashboard Visual Interpretation Guide

> This document explains every visual on the Netflix Power BI dashboard — what it shows, why it matters, and what story it tells.

---

## Overview

The dashboard is a single-page interactive report built in Power BI. It contains **4 KPI cards** across the top and **5 detailed visuals** below. All visuals are interlinked — clicking any element filters every other visual on the page.

---

## Section 1 — KPI Cards (Top Row)

KPI cards give an immediate **at-a-glance snapshot** of the library's scale. They answer the question: *"How big is this dataset?"*

---

### 🔢 Total Titles

| Detail | Value |
|--------|-------|
| **What it shows** | The total number of Netflix titles in the dataset |
| **Value** | **8,807** |
| **Formula** | `COUNT(show_id)` — counts every row in the table |
| **Why it matters** | It's the baseline number. Every other visual is a breakdown of this number. |
| **How to interpret** | "Netflix's catalogue, as captured in this dataset, has 8,807 titles — including both movies and TV shows." |

---

### ⭐ Total Ratings

| Detail | Value |
|--------|-------|
| **What it shows** | The number of **unique rating categories** used across all titles |
| **Value** | **17** (14 valid + 3 data anomalies) |
| **Formula** | `DISTINCTCOUNT(rating)` |
| **Why it matters** | Shows how diverse Netflix's age/maturity targeting is — from children's content (TV-Y) to adult content (TV-MA, NC-17). |
| **How to interpret** | "Netflix uses 14+ distinct rating labels to categorise content by audience maturity, covering everything from toddler-friendly shows to adult dramas." |

---

### 🎭 Total Genres

| Detail | Value |
|--------|-------|
| **What it shows** | The number of **distinct genre tags** assigned across all titles |
| **Value** | **42** |
| **Formula** | Distinct count after splitting the `listed_in` column by commas |
| **Why it matters** | Reveals how broad Netflix's content taxonomy is. Titles span from Documentaries to Anime to Stand-Up Comedy. |
| **How to interpret** | "With 42 unique genre labels, Netflix caters to virtually every taste, making genre diversity a key part of their content strategy." |

---

### 🌍 Locations

| Detail | Value |
|--------|-------|
| **What it shows** | The number of **distinct countries** from which Netflix content originates |
| **Formula** | Distinct count after splitting the `country` column by commas |
| **Why it matters** | Highlights Netflix's global footprint — it is not a US-only platform; it sources content from across the world. |
| **How to interpret** | "Netflix is a truly global platform, with titles sourced from dozens of countries, reflecting its international expansion strategy." |

---

## Section 2 — Genre by Total Titles (Horizontal Bar Chart)

**What is it?**  
A horizontal bar chart ranking all 42 genres by the number of titles they contain.

**What does it show?**  
The genres that dominate Netflix's library. The top genres in the dataset are:

| Genre | Approximate Title Count |
|-------|------------------------|
| International Movies | ~2,752 |
| Dramas | ~2,427 |
| Comedies | ~1,674 |
| International TV Shows | ~1,351 |
| Documentaries | ~869 |
| Action & Adventure | ~859 |

**What insight does it give?**  
- **Dramas and Comedies** are the backbone of Netflix's catalogue — timeless, broadly appealing genres.
- **International content** (Movies + TV Shows) ranks #1 and #4, showing Netflix's massive investment in non-English content for global subscribers.
- **Documentaries** are strong at #5, indicating strong factual/educational content.

**Interview talking point:**  
"When I look at the genre distribution, the most striking insight is that International Movies is the #1 category. This tells us Netflix has deliberately globalised its catalogue — likely to serve its 190+ country subscriber base."

---

## Section 3 — TV Shows vs Movies (Donut / Pie Chart)

**What is it?**  
A donut or pie chart showing the split between **Movies** and **TV Shows** in the catalogue.

**What does it show?**

| Type | Count | Percentage |
|------|-------|------------|
| Movie | 6,131 | ~69.6% |
| TV Show | 2,676 | ~30.4% |

**What insight does it give?**  
- Movies outnumber TV Shows by more than **2:1**. Netflix's library is predominantly a movie platform by volume.
- However, TV Shows drive **more watch-hours** and subscriber retention — this visual paired with external knowledge creates a rich discussion point.
- From a content strategy lens, the investment in originals (like Stranger Things, Squid Game) is in the TV Show segment despite lower volume.

**Interview talking point:**  
"Although movies make up ~70% of the catalogue by count, it's the TV show segment that drives subscriber lock-in and binge-watching behaviour. This visual prompts the important question: *Does catalogue size matter more than depth?*"

---

## Section 4 — Ratings by Total Titles (Bar Chart)

**What is it?**  
A bar chart showing how many titles fall under each maturity rating.

**What does it show?**  
The audience maturity breakdown of the entire catalogue:

| Rating | Count | Audience |
|--------|-------|----------|
| TV-MA | 3,207 | Mature adults (17+) |
| TV-14 | 2,160 | Teens (14+) |
| TV-PG | 863 | Parental guidance |
| R | 799 | Restricted (17+) |
| PG-13 | 490 | Parents cautioned (13+) |
| TV-Y7 | 334 | Children (7+) |
| TV-Y | 307 | All children |
| PG | 287 | Parental guidance |
| TV-G | 220 | General audiences |

**What insight does it give?**  
- **TV-MA alone accounts for ~36%** of all titles — Netflix's primary audience is adults.
- Combined TV-MA + TV-14 = **~60% of the catalogue** targets teens and adults.
- Children's content (TV-Y, TV-Y7, TV-G) exists but is proportionally small, suggesting a strategic focus on adult subscribers.

**Interview talking point:**  
"Netflix's content is predominantly adult-focused. Over 60% of the catalogue is rated for audiences 14 and older. This has implications for family subscription plans and content moderation features."

---

## Section 5 — Top 10 Countries by Movies and TV Shows (Map or Bar Chart)

**What is it?**  
A chart (map or grouped bar) showing which countries produce the most Netflix content, split by content type.

**What does it show?**

| Rank | Country | Titles |
|------|---------|--------|
| 1 | United States | 3,690 |
| 2 | India | 1,046 |
| 3 | United Kingdom | 806 |
| 4 | Canada | 445 |
| 5 | France | 393 |
| 6 | Japan | 318 |
| 7 | Spain | 232 |
| 8 | South Korea | 231 |
| 9 | Germany | 226 |
| 10 | Mexico | 169 |

**What insight does it give?**  
- The **United States** is the dominant content creator — nearly 42% of all titles originate there.
- **India** is a strong #2, reflecting Bollywood's massive output and Netflix's investment in the Indian market.
- **South Korea** (Squid Game, Kingdom, Crash Landing On You) punches above its weight in cultural impact despite being at #8 by count.
- **Europe** (UK, France, Germany, Spain) collectively provides significant content, aligning with Netflix's European expansion.

**Interview talking point:**  
"The US dominates by volume, but the rise of India, South Korea, and Spain in the rankings signals Netflix's pivot toward regional content. *Money Heist* from Spain and *Squid Game* from South Korea became global phenomena — this chart shows where the next wave of hit content may come from."

---

## Section 6 — Release Year Trend (Line / Area Chart)

**What is it?**  
A line or area chart showing the number of titles by their **original release year**, from historical content up to 2021.

**What does it show?**  
A sharp upward growth curve, especially from 2015 onwards:

| Year | Titles |
|------|--------|
| 2015 | 560 |
| 2016 | 902 |
| 2017 | 1,032 |
| 2018 | 1,147 |
| 2019 | 1,030 |
| 2020 | 953 |
| 2021 | 592 *(partial year)* |

**What insight does it give?**  
- **2018 is the peak production year** — Netflix's aggressive content spending period (they spent $12B+ on content in 2018).
- The **2020 dip** is partly attributed to COVID-19 production shutdowns.
- The **2021 figure appears lower** because the dataset was likely captured mid-year (September 2021), not at year-end.
- Pre-2010 content exists in the catalogue (classic films and shows), but the volume is low.

**Interview talking point:**  
"The release year trend is a proxy for Netflix's content investment timeline. The surge from 2015 to 2018 aligns with Netflix's global expansion phase. The 2020 plateau shows COVID's impact on production. This kind of trend analysis helps content teams plan future acquisition strategies."

---

## How to Combine the Visuals Into a Business Story

When presenting this dashboard, use this narrative flow:

1. **Start with scale** → "Netflix has 8,807 titles across 42 genres, 17 rating categories, and content from dozens of countries."
2. **Zoom into content mix** → "Nearly 70% are movies, but TV shows drive deeper engagement."
3. **Explore genre strategy** → "International content and Dramas dominate — Netflix bets on emotional storytelling globally."
4. **Understand the audience** → "60%+ of content is rated for adults (TV-MA/TV-14), making this a primarily adult-oriented platform."
5. **Map the geography** → "The US leads, but India and South Korea are rising content powerhouses."
6. **Trace the growth** → "Content volume surged from 2015–2018, peaking at 1,147 titles in 2018, reflecting Netflix's aggressive expansion era."

> **Bottom line:** Netflix has built a globally diverse, adult-oriented, movie-heavy catalogue that grew explosively between 2015–2019, with a strategic pivot toward international originals to win subscribers worldwide.
