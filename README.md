# Data Scientist Wages vs. Housing Costs Across U.S. Metros

**WGU Data Analytics Capstone** · Tanner West · *Status: in progress (data prep and EDA complete; regression underway)*

Do data scientist wages rise in proportion to local rents, or do high-cost metros leave new graduates with a heavier rent burden? This project merges federal wage and rent data for 279 U.S. metro areas and uses a log-log regression to find out, and to flag metros where pay is high relative to what local rents would predict.

<!-- TODO: add a figure here once exported, e.g. the log-log scatter from notebooks/03_eda.ipynb
![Log median wage vs. log median rent](reports/figures/log_wage_vs_log_rent.png)
-->

## The Question

**Organizational need (fictional stakeholder):** A university career services office wants to advise graduating data science students on where their starting salaries will stretch furthest.

**Research question:** Across U.S. metros, how does the median wage for data scientists scale with local rents?

**Primary test:** Log-log OLS regression of `ln(median wage)` on `ln(2-bedroom rent)`, testing H₀: slope = 1.
- Slope = 1 → wages rise proportionally with rents (rent burden is flat across metros).
- Slope < 1 → wages rise more slowly than rents, so higher-rent metros carry a heavier burden.
- Residuals identify metros that pay more (or less) than their rent level predicts.

The original project proposal, including its initial hypothesis, is in [`docs/`](docs/).

## Data

| Source | Description | Used for |
|---|---|---|
| [BLS Occupational Employment and Wage Statistics (OEWS)](https://www.bls.gov/oes/), May 2025, metropolitan areas | Survey-based wage estimates by occupation and metro | Data Scientists (SOC 15-2051): median and 25th-percentile annual wage, employment counts, standard errors |
| [HUD Fair Market Rents (FMR)](https://www.huduser.gov/portal/datasets/fmr.html), FY2026 | Rent-plus-utilities standards by area and bedroom count | 2-bedroom rent by metro |

Both files are downloaded by a script (`src/download_data.py`), which records the URL, date, and SHA-256 hash of each file in `data/raw/download_log.json`.

## Repository Layout

```
├── data/
│   ├── raw/            # Downloaded files (not tracked in Git; recreate with the download script)
│   ├── interim/        # Intermediate parquet files
│   └── processed/      # Analysis-ready dataset
├── docs/               # Proposal, data sources, data dictionary
├── notebooks/
│   ├── 01_data_loading.ipynb         # Load both sources, assess quality and completeness
│   ├── 02_cleaning_and_merge.ipynb   # Parse area codes, aggregate rents, merge
│   ├── 03_eda.ipynb                  # Descriptive analysis, rent-burden metrics, outliers
│   └── 04_regression_models.ipynb    # Log-log OLS and diagnostics (in progress)
├── reports/            # Methodology and executive summary (in progress)
└── src/
    └── download_data.py
```

## How to Run

```bash
git clone https://github.com/tannerwest-analyst/Capstone_Analysis.git
cd Capstone_Analysis
pip install -r requirements.txt     # TODO: add this file with pinned versions
python src/download_data.py         # downloads raw data and writes the download log
# then run notebooks 01 → 04 in order
```

## Method and Key Decisions

- **Geography matching.** OEWS uses metro area codes; HUD's `FMR_CODE` embeds the metro code plus a subdivision code. I parse the metro code out of `FMR_CODE` and join on it.
- **Subdivisions.** Some metros have multiple FMR subdivisions (57% have just one). I aggregate to one rent per metro (mean, median, min, and max are all kept). `rent_median` is the median across subdivisions, not a market-rent median. FMR is a rent *standard* set by HUD.
- **Suppressed values.** OEWS marks suppressed estimates with `*`/`**`. Metros with suppressed wage or employment values are dropped, leaving 279 metros in the merged dataset.
- **Bedroom count.** The main analysis uses 2-bedroom FMR. All options are available for analysis, but 2-bedroom is used as a middle baseline.
- **Burden metrics.** Annual rent ÷ annual wage, calculated at both the median wage and the 25th-percentile wage (used as an entry-level proxy).

## Preliminary Findings (EDA)

*Descriptive only; regression results will replace this section.*

- Across the 279 metros, rent for a 2-bedroom averages about **17%** of the median data scientist wage (about **22%** at the 25th-percentile wage), below the common 30% affordability threshold.
- Burden varies widely: from about **9%** (San Juan, PR; Idaho Falls, ID) to about **36–39%** (Waterbury-Shelton, CT; Santa Cruz-Watsonville, CA).
- Wages and rents show a roughly linear relationship on the log-log scale, which supports the planned regression.
- Wage estimates are less precise in small metros (relative standard error is higher where few data scientists are employed), which will be handled in the modeling.

## Limitations

- OEWS wages are survey estimates with sampling error, which is largest in small metros.
- Some metros have very few data scientists (for example, Santa Cruz-Watsonville has an estimated 80), so a handful of observations may have outsized influence. Outliers such as Idaho Falls, ID and San Juan, PR will be examined in the diagnostics.
- Rent is a federal standard, not observed market rent, and says nothing about other costs of living.
- The analysis measures association across metros, not causation.

## Roadmap

- [x] Data download script with hash logging
- [x] Load and quality assessment
- [x] Cleaning, merge, and rent aggregation
- [x] Exploratory analysis and burden metrics
- [ ] Log-log OLS regression, slope test, and residual analysis
- [ ] Diagnostics and robustness checks (outliers, weighting by sampling error)
- [ ] Methodology write-up and executive summary
- [ ] Stretch goal: public interactive tool for the career services audience

## Data Sources and Citations

- U.S. Bureau of Labor Statistics. *Occupational Employment and Wage Statistics, May 2025: Metropolitan and Nonmetropolitan Area Estimates.* https://www.bls.gov/oes/
- U.S. Department of Housing and Urban Development. *Fair Market Rents, FY2026.* https://www.huduser.gov/portal/datasets/fmr.html
