# Amazon Prime TV Shows and Movies — Exploratory Data Analysis

An individual Exploratory Data Analysis (EDA) capstone project examining Amazon Prime Video's catalog composition, release trends, ratings, popularity, and cast/crew patterns.

## Dashboard View
<img width="2212" height="1350" alt="Amazon prime movies and TV show dashboard look" src="https://github.com/user-attachments/assets/a0379ad1-5175-46ec-87b0-49837741daed" />

## Dataset Overview
- **`titles.csv`** (+9K titles, 15 columns): Includes title metadata (`id`, `title`, `show_type`/`type`, `description`, `release_year`, `age_certification`, `runtime`, `genres`, `production_countries`, `seasons`) and platform/rating metrics (`imdb_id`, `imdb_score`, `imdb_votes`, `tmdb_popularity`, `tmdb_score`).
- **`credits.csv`** (+124K records, 5 columns): Includes cast and crew details (`person_ID`, `id`, `name`, `character_name`, `role` for `ACTOR` and `DIRECTOR`).

## Business Objective & Problem Statement
Analyze Prime Video's catalog to answer key business questions around:
- **Content Diversity:** Dominant genres, categories, age certifications, and movie vs. show mix.
- **Regional Availability:** Production country concentration and international breadth.
- **Trends Over Time:** How the catalog and release volume have evolved across years.
- **Ratings vs. Popularity:** Relationship between IMDb/TMDB scores, votes/popularity, runtime, and recurring talent.

## Tech Stack
- **Data Manipulation & Numerics:** Python, Pandas, NumPy
- **Visualization:** Matplotlib, Seaborn
- **Outputs:** `amazon_prime_titles_cleaned.csv`, `amazon_prime_credits_cleaned.csv`

## Data Wrangling & Feature Engineering
- Removed duplicate rows from `titles` and `credits` and verified unique title IDs.
- Imputed missing numeric fields (`runtime`, `seasons`, `imdb_score`, `imdb_votes`, `tmdb_popularity`, `tmdb_score`) with median values and categorical fields (`age_certification`, `description`) with `"Unknown"`.
- Standardized text fields, cleaned bracketed list strings for `genres` and `production_countries`, and cast numeric fields to appropriate types.
- Engineered `content_age` and `rating_category` (`Low`, `Average`, `Good`, `Excellent`), checked IMDb score outliers via IQR, and merged `titles` with `credits` on `id` for cast/crew analysis.

## Key Insights
- **Catalog Growth:** Content volume expanded sharply after the mid-2010s.
- **Genre & Regional Concentration:** A subset of genres and production countries accounts for a large share of titles, while niche genres sometimes achieve strong average ratings.
- **Quality vs. Popularity:** Popularity/votes and ratings show weak-to-moderate correlation, meaning high-rated titles are not always the most visible.
- **Talent & Runtime:** Certain actors and directors appear repeatedly across titles, and runtime distributions differ clearly between movies and shows.

## Strategic Recommendations
- Balance movies and TV shows to support both new subscriber acquisition and ongoing retention/binge engagement.
- Diversify genres and production regions while using recommendation features to surface high-rated, lower-visibility titles.
- Use rating, runtime, and cast/crew trends to guide content acquisition and promotional strategy.

## How to Run
1. Clone the repository and open the EDA notebook.
2. Install required libraries (`pandas`, `numpy`, `matplotlib`, `seaborn`).
3. Update the file paths for `titles.csv` and `credits.csv` (if running outside Google Colab) and execute the notebook cells in order.
