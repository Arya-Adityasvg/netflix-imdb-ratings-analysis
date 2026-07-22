# Netflix Content & Ratings Analysis

Netflix's public catalog dataset only contains **content ratings** (age classifications like TV-MA, PG-13) — not quality ratings. This project merges Netflix's catalog with real IMDb ratings to answer a different question: **what does Netflix actually add, and is it any good?**

## Data Sources

- **Netflix Titles** — ~8,800 titles (TidyTuesday mirror of the Shivam Bansal Kaggle dataset): title, type, country, release year, date added, genre, content rating.
- **IMDb Non-Commercial Datasets** (`title.basics.tsv.gz`, `title.ratings.tsv.gz`) — public datasets from datasets.imdbws.com, filtered to movies/TV series/mini-series with a rating attached (~487K titles after filtering).

No shared ID exists between these two sources, so titles were matched by **normalized title name + release year** (tolerance of ±1 year to account for regional release date differences).

## Methodology

1. Cleaned and normalized titles in both datasets (lowercased, punctuation replaced with spaces, whitespace collapsed) to make matching possible.
2. Merged on normalized title, then de-duplicated by keeping the closest year match per Netflix title, discarding matches more than 1 year apart.
3. **Manually validated a random sample of 15 matches** against IMDb/Google search — 100% were correct, real titles.
4. Final match rate: **77.3%** (5,510 of 7,129 Netflix titles matched to an IMDb rating). The remaining 22.7% either aren't indexed on IMDb under a matching title, or use regional/retitled names that didn't normalize to the same string.

## Key Findings

1. **Ratings distribution**: Netflix's catalog averages 6.40 on IMDb, with most titles falling between 6-8 — solidly "decent," rarely exceptional (almost nothing above 9).
2. **TV Shows outrate Movies**, and consistently so: 6.94 average vs 6.20 for movies. This isn't just an aggregate effect — it holds true across nearly every individual genre pairing, likely because weak TV shows get cancelled while every movie ships as a "complete" product regardless of quality.
3. **Content volume ≠ content quality**: the United States produces by far the most titles but doesn't crack the top 15 countries by average rating. South Korea (7.04) and Japan (6.96) lead on quality despite far smaller catalogs.
4. **Popularity ≠ quality**: correlation between number of IMDb votes and average rating is just 0.20 — a widely-watched title is only weakly more likely to be a *good* title.
5. **Catalog growth**: title additions grew steadily from 2015, peaking around 2019 (~2,000 titles/year), with a slight dip in 2020.

## Limitations

- The Netflix dataset snapshot ends abruptly on **January 16, 2021** — any year-over-year trend chart must exclude that partial final year, or it falsely reads as a catalog collapse.
- Unmatched titles skew toward more recent releases (median release year 2017), likely due to IMDb indexing lag or regional title variants for newer/international content.
- The 30-title minimum threshold used for country/genre rating comparisons is a judgment call balancing statistical reliability against sample coverage, not a statistically derived cutoff.
- IMDb ratings reflect self-selected voters, not a representative sample of all viewers — a known, general limitation of IMDb-based analysis, not specific to this project.

## Tools Used

Python, Pandas, Seaborn, Matplotlib — Google Colab

## Files

- `netflix_ratings_analysis.ipynb` — full analysis notebook
- `netflix_imdb_merged.csv` — cleaned, merged dataset checkpoint (7,129 rows)
