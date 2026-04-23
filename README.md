# E-Commerce Funnel Analysis

This repository contains a personal analysis project focused on e-commerce funnel behavior across October and November 2019.

The work is centered in [funnel_analysis.ipynb](/Users/mk/ecommerce-funnel-analysis/funnel_analysis.ipynb), where I used DuckDB to query large event-level CSV files directly and built out profiling, funnel analysis, segmentation, statistical checks, and revenue sizing.

## Project Snapshot

The analysis is based on a two-month behavioral dataset with:

- 109.9M events
- 5.3M users
- 207K products
- roughly 15GB of raw CSV data

The project focuses on a few core questions:

- Where is the main drop-off in the customer funnel?
- How much purchasing happens outside a standard cart flow?
- Which categories, price tiers, and time patterns behave differently?
- What parts of the funnel look most worth improving?

## Main Findings

- The biggest drop happens at the `view -> cart` step. About 19.8% of viewers add something to cart.
- Once users cart, the funnel is much stronger: about 66.2% go on to purchase.
- About 18.9% of purchasers buy without any recorded cart event.
- Cart abandonment is substantial: about 46.3% of users who cart do not purchase.
- Weekend activity shows stronger observed conversion than weekday activity, though that comparison is treated descriptively.

## What The Notebook Covers

| Section | Focus |
|---------|-------|
| 1-3 | Setup, data profiling, and data quality |
| 4-5 | Behavioral discovery and question framing |
| 6-8 | Funnel definitions, sampling, and user-level tables |
| 9-10 | Core funnel analysis and segmentation |
| 11 | Statistical validation |
| 12 | Revenue impact and scenario analysis |
| 13-14 | Recommendations, executive summary, and Tableau export |

## Project Files

- [funnel_analysis.ipynb](/Users/mk/ecommerce-funnel-analysis/funnel_analysis.ipynb) - main analysis notebook
- [tableau_export.csv](/Users/mk/ecommerce-funnel-analysis/tableau_export.csv) - aggregated export for dashboarding
- [requirements.txt](/Users/mk/ecommerce-funnel-analysis/requirements.txt) - Python dependencies

## Tools Used

- `DuckDB`
- `pandas`
- `numpy`
- `statsmodels`
- `scipy`
- `plotly`
- `matplotlib`
- `seaborn`
- `Jupyter`

## Data Source

Source dataset: [Kaggle - eCommerce behavior data from multi-category store](https://www.kaggle.com/datasets/mkechinov/ecommerce-behavior-data-from-multi-category-store)
