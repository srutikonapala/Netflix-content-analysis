# 🎬 Netflix Content Analysis | Power BI Dashboard

An interactive Power BI dashboard that explores a Netflix content catalog (2005–2024) to show how the library splits between movies and TV shows, which genres, countries, and ratings dominate, and how releases have changed over time.

## 🎯 Business Questions

- What is the balance between Movies and TV Shows in the catalog?
- Which genres and countries contribute the most titles?
- How has content volume changed over the years?
- Which audience ratings are most common?

## 📊 Key Metrics

| Metric | Value |
|---|---|
| Total Titles | 200 |
| Total Movies | 96 |
| Total TV Shows | 104 (52%) |
| Average Titles per Year | 10.0 |

## 🔍 Key Insights & Recommendations

| Insight | Recommendation |
|---|---|
| TV Shows make up 52% of titles, a near-even split with Movies. | Keep the balanced mix. Shows drive repeat viewing and movies bring in new subscribers, so a heavy skew either way isn't needed. |
| **Action** and **Comedy** lead genres (~27 titles each), followed closely by Romance, Sci-Fi, and Documentary. | Genre spread is even, so there is no over-reliance on one genre. Use viewing data to decide where to invest further. |
| **Japan** has the most titles (~26), followed by Australia, Canada, and India. The US is mid-table. | Continue investing in international content, especially Japan, and look at under-represented markets for growth. |
| Releases peaked in **2024** (~16 titles) and **2011** (~14), with a low in **2018** (~5). | Investigate what drove the 2018 dip and what drove the 2024 surge, to guide future release planning. |
| **PG-13** and **TV-14** are the most common ratings, with **TV-MA** the lowest of the top five. | The catalog skews toward broad, teen-and-family audiences. Add more mature content if targeting adult subscribers. |

## 🧰 Tools & Skills Used

- **Power BI Desktop**: data modeling, visuals, slicers, interactivity
- **DAX**: measures for total titles, TV Shows %, and average titles per year
- **kaggle**,**Excel**: data source and cleaning 

## 🖥️ Dashboard Features

- KPI cards for movies, TV shows, TV Shows %, and average titles per year
- Movies vs. TV Shows comparison
- Titles by release year trend
- Top genres, content by country, and rating distribution
- Slicers for **Type**, **Country**, **Genre**, and **Release Year**
