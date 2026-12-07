# Netflix Content Analytics | Power BI

An interactive Power BI report built to explore a Netflix-style content catalogue. The report contains a main dashboard for content-library analysis and a second page showcasing DAX exercises.

## Dashboard Preview

### Content Library Overview

![Netflix Content Analytics dashboard](images/netflix-dashboard.webp)

### DAX Tasks

![Netflix DAX tasks page](images/dax-tasks-page.webp)

## Project Objectives

- Explore the distribution of movies and TV shows.
- Compare catalogue size across countries and genres.
- Review content added over time.
- Provide interactive filtering and a detailed content table.
- Practise DAX measures and calculations using the dataset.

## Report Pages

### 1. Dashboard — Content Library Overview

The main report page includes:

**KPI cards**
- Total Contents: 1,200
- TV Shows: 403
- Movies: 797
- Total Seasons: 2,713

**Slicers**
- Country
- Type
- Genre
- Release Year
- Director

**Visuals**
- Top countries by content
- Movie and TV Show split
- Top genres
- Content added by year
- Content details table

### 2. Tasks — DAX Practice

The second page presents the DAX exercises completed with the report, including:

- Total content count
- Longest and shortest movie duration
- Movie and TV Show counts
- Distinct title count
- Country-level content count and content share
- Total seasons calculations using `SUM` and `SUMX`
- Country, genre, and title slicers

## Dataset Structure

The dataset table used in the Power BI model contains the following fields:

| Field | Description |
|---|---|
| `Netflix_ID` | Unique content identifier |
| `Title` | Content title |
| `Type` | Content type, such as Movie or TV Show |
| `Director` | Director name |
| `Country` | Country associated with the content record |
| `Date_Added` | Date the content was added to the catalogue |
| `Release_Year` | Original release year |
| `Rating` | Content rating |
| `Duration` | Original duration field, containing movie duration or TV-show season text |
| `Genre` | Genre/category of the content |
| `Seasons` | Season-related source field |
| `Duration_Minutes` | Numeric movie-duration field used for duration analysis |
| `Season_Count` | Numeric season-count field used for season analysis |
| `Content_Units` | Numeric content-unit field used in content-count calculations |

The final four fields support the report's numeric calculations and analysis. Their exact transformation logic should be documented alongside the Power Query or DAX definitions when those formulas are confirmed.

## Tools & Skills

- Microsoft Power BI
- DAX (Data Analysis Expressions)
- Data preparation and data modelling
- KPI design
- Interactive slicers and report navigation
- Data visualization

## Repository Contents

- `Netflix_Content_Analytics.pbix` — Power BI report file
- `images/netflix-dashboard.webp` — main dashboard screenshot
- `images/dax-tasks-page.webp` — DAX tasks page screenshot

## Dataset Source

The original dataset URL and its license/usage terms have not yet been confirmed. They will be added here once the source is identified.

## Notes

- KPI values shown above reflect the supplied dashboard screenshots. Values can change when report filters are applied.
- The dataset preview shared for documentation contains some rows where the duration-related and derived numeric fields appear inconsistent. These records should be checked against the original workbook before describing the transformation rules as final.
- This repository contains a learning project and is not affiliated with or endorsed by Netflix.
