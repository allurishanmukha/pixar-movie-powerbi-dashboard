# Pixar Movie Data Analysis — Power BI Dashboard

An interactive Power BI report analyzing all 28 Pixar theatrical releases (1995–2024) across financial performance and audience reception — budget, revenue, profit, ROI, critic/audience ratings, genres, and runtime.

This project was completed as the final assignment for **MIS 4397/7397: Cloud Data Visualization** at the **University of Houston** (Instructor: Dr. Andy Netzel, Spring 2026). It was built solo, specifically to demonstrate Power BI dashboard design and DAX/data-modeling skills — including custom tooltips, cross-filtering, slicer panels, and in-report navigation buttons.

## Dashboards

The report contains two connected dashboard pages, linked by navigation buttons in the top-right corner of each.

### 1. Financial Overview

Focuses on budget, revenue, profit, and ROI across the franchise.

![Financial Overview Dashboard](financial_overview.png)

- **KPI cards** — Total Budget ($4.35B), Total Revenue ($17.04B), Total Profit ($12.69B), ROI (291.69%)
- **Bar chart** — Top 10 films by profit
- **Scatter plot** — Budget vs. worldwide box office revenue, colored by film
- **Column chart** — Profit margin by year
- **Line chart** — Revenue by year
- **Slicer panel (left)** — filter by Year and Film
- **Custom tooltip** — detailed per-film metrics (budget, revenue, profit, ratings)

### 2. Movie Performance Overview

Focuses on critic/audience reception, genre mix, and runtime.

![Movie Performance Overview Dashboard](movie_performance_overview.png)

- **Bar chart** — Movies by genre
- **Scatter plot** — IMDb rating vs. Rotten Tomatoes score, with trendline
- **Bar chart** — Runtime distribution (Under 90 / 90–99 / 100–109 / 110+ minutes)
- **Line chart** — Average IMDb rating by year
- **Dropdown slicers (top)** — Genre and Film
- **Custom tooltips** — film list (count + names) and runtime detail (group, count, films)

> **Note:** GitHub can't render `.pbix` files inline — the screenshots above are static previews. Open [`ALLURI_Pixar.pbix`](ALLURI_Pixar.pbix) in Power BI Desktop to explore the dashboards interactively (cross-filtering, tooltips, slicers, and navigation all work live).

## Key Insights

- Pixar films generate high revenue relative to budget — worldwide box office revenue outpaces production budget by a wide margin across nearly the entire catalog.
- IMDb and Rotten Tomatoes scores show a positive correlation, with a handful of notable outliers (e.g., *Cars 2* and *Lightyear* score lower on both).
- Most films fall within a 90–109 minute runtime, Pixar's consistent "sweet spot" for feature length.
- Animation and Adventure dominate the genre mix, with Comedy and Fantasy as common secondary tags.
- Average IMDb ratings stay strong overall, with a sharp single-year dip around 2011 (*Cars 2*) before recovering.

## Dataset

Six related CSV files plus a data dictionary, covering all 28 Pixar films from *Toy Story* (1995) through *Inside Out 2* (2024). This is a well-known, publicly available Pixar dataset (sourced from IMDb, Rotten Tomatoes, Metacritic, CinemaScore, and box office reporting) commonly used for data analysis practice — no proprietary or personal data is included.

| File | Description |
|---|---|
| `pixar_films.csv` | Core film metadata — release date, runtime, rating, plot summary |
| `pixar_people.csv` | Director, producer, and writer credits per film |
| `genres.csv` | Genre and subgenre tags per film |
| `box_office.csv` | Budget and box office earnings (US/Canada, international, worldwide) |
| `public_response.csv` | Rotten Tomatoes, Metacritic, CinemaScore, and IMDb scores |
| `academy.csv` | Academy Award nominations and wins per film |
| `pixar_data_dictionary.csv` | Field-level description of every column across the tables above |

Full field definitions are in [`pixar_data_dictionary.csv`](pixar_data_dictionary.csv).

## Approach

- Cleaned and joined the six source tables into a single Power BI data model.
- Created runtime bucket groups (Under 90, 90–99, 100–109, 110+ minutes) for clearer distribution analysis.
- Designed complementary visuals across both dashboards to capture financial and non-financial trends.
- Enabled cross-filtering across visuals for interactive exploration.
- Built custom tooltip pages (film list, runtime detail) to surface extra context without cluttering the main visuals.
- Added navigation buttons so the two dashboards function as a single connected report.

## Contents

| File | Description |
|---|---|
| `ALLURI_Pixar.pbix` | Power BI report — open in Power BI Desktop |
| `ALLURI_Report.pdf` | Full project write-up (overview, approach, dashboard breakdown, key insights, assumptions/challenges) |
| `financial_overview.png` | Screenshot — Financial Overview dashboard |
| `movie_performance_overview.png` | Screenshot — Movie Performance Overview dashboard |
| `pixar_films.csv`, `pixar_people.csv`, `genres.csv`, `box_office.csv`, `public_response.csv`, `academy.csv` | Source datasets |
| `pixar_data_dictionary.csv` | Data dictionary for all tables |

## Author

**Shanmukha Alluri**
[LinkedIn](https://linkedin.com/in/shanmukha-alluri/) · [GitHub](https://github.com/allurishanmukha)
