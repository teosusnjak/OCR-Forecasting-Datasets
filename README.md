# Central-bank policy-rate forecasts across vintages

**New Zealand, Sweden and Norway · Quarterly data · Study snapshot, 8 December 2026**

What did each central bank think its policy rate would be a year ahead, and what rate actually prevailed? This repository pairs published interest-rate paths with the economic outlook available in the same release. Repeated forecasts of the same quarter remain separate observations, so readers can follow revisions across releases or compare different forecast horizons.

The data accompany Teo Susnjak’s *Recalibrating the Reserve Bank of New Zealand’s Medium-Term Official Cash Rate Projections*. New Zealand is the development study. Sweden and Norway are external tests. The preprint has not yet been posted to arXiv.

[Open the worked notebook](Explore_forecast_data.ipynb) · [Download the forecast panel](data/forecast_panel.csv) · [Read the data dictionary](DATA-DICTIONARY.md) · [Inspect the source register](sources/bank_sources.csv) · [See coverage and verification](COVERAGE.md)

![Ordinary RBNZ Official Cash Rate paths and the daily-weighted realised quarterly average](figures/figure-1-ocr-paths.png)

*Each dotted line follows one of the 34 ordinary New Zealand OCR vintages. The black line shows the average OCR in force over all calendar days of each target quarter. The shaded interval marks the dual-mandate release window.*

## What the archive covers

| Country | First to last vintage | Vintages | Release–quarter rows | Ordinary published rate projections | Last realised rate quarter |
|---|---|---:|---:|---:|---|
| New Zealand | Mar 2008 – Feb 2026 | 71 | 945 | 442 | 2026 Q1 |
| Sweden | Feb 2007 – Sep 2026 | 106 | 1,371 | 1,371 | 2026 Q3 |
| Norway | Oct 2008 – Sep 2026 | 70 | 910 | 910 | 2026 Q3 |

The New Zealand archive starts with macroeconomic projections. Its **ordinary OCR paths start in November 2016**. The 945 rows also preserve macro-only observations and separately classified short-rate proxies and lower-bound-era paths. Of the 442 ordinary forecasts, 364 have realised outcomes in this snapshot. The remaining 78 show what the bank projected beyond the outcome cutoff.

The full panel and the evaluation sample answer different questions. For example, Norway has 70 releases in the panel. Only 35 releases contribute to its 102 scored medium-horizon cases after the study’s checks on input coverage, forecast continuity and training history.

## Start with four CSV tables

| File | One row per | Contents |
|---|---|---|
| [Forecast panel](data/forecast_panel.csv) | Country × vintage × target quarter | Published rates, inflation, activity and labour-market projections, target inflation measure and horizon |
| [Vintages](data/vintages.csv) | Country × vintage | Date precision, domestic vintage label and policy rate at the forecast origin |
| [Quarterly outcomes](data/quarterly_outcomes.csv) | Country × target quarter | Calendar-day-weighted mean rate, quarter-end rate and New Zealand historical macro series |
| [Rate history](data/policy_rate_history.csv) | Country × series × date | Observations behind the quarterly means and the separate Norwegian announcement-date series |

The files use UTF-8 CSV with a header row and blank fields for unavailable values. Rates are in percent. A rate of 2.5 means 2.5%. Join outcomes by **country and target quarter**. Join release information by **country and vintage**. A Nordic vintage has a publication day, while a New Zealand vintage identifies a month. Collapsing all releases to their calendar quarter would discard distinct Nordic forecasts.

The [study tables](study/) hold dated forecast cases, Taylor inputs and benchmark comparisons used in the paper. The [sources folder](sources/) records source identities, field classifications and Norwegian data recoveries. These tables are supplementary to the four core files. The only executable analysis in the repository is the introductory data notebook.

## Run the notebook

Download the complete repository and open a terminal in its top-level folder. With Python 3.11 in a fresh environment, run:

```sh
python -m pip install -r requirements.txt
python -m jupyterlab Explore_forecast_data.ipynb
```

Select the Python kernel for that environment and choose **Restart Kernel and Run All Cells**. The notebook checks the CSV checksums, constructs a pandas panel indexed by country, vintage and target quarter, displays a Norwegian forecast path, and redraws both figures from the local data. The saved notebook includes the output for readers who prefer to browse it on GitHub.

![Cross-vintage distribution of ordinary RBNZ Official Cash Rate projections](figures/figure-2-ocr-distribution.png)

*For each target quarter, the bands show the 10th–90th and 25th–75th percentiles across published vintages. The forecasts contributing to any one band have different leads. These bands measure dispersion across releases.*

## What the study found

At nine to fifteen months, the New Zealand outlook-based correction reduced mean absolute error from **0.991 to 0.595 percentage points** across 54 forecasts from 19 releases. It improved 43 of those forecasts. A rate-only benchmark evaluated later on the same cases reached **0.556 percentage points**. Selection among ten candidate corrections and dependence across releases limit the evidence that the gain will recur.

The portable correction used the same predictor definitions across countries and was fitted separately to each bank’s own history. Its performance against each bank’s published path varied by country.

| Country | Scored forecasts | Published path MAE (pp) | Portable correction MAE (pp) | Reduction in MAE (bp) |
|---|---:|---:|---:|---:|
| New Zealand | 54 | 0.991 | 0.765 | +22.6 |
| Sweden | 273 | 0.461 | 0.609 | −14.8 |
| Norway | 102 | 0.443 | 0.675 | −23.2 |

Positive reductions indicate a more accurate correction. The [dated medium-horizon forecasts](study/medium_horizon_forecasts.csv) distinguish the New Zealand mandate-specific correction from the portable one.

## Sources and citation

The central banks supplied the underlying series. New Zealand’s economic outlook comes from Monetary Policy Statements. The Nordic extraction uses the Riksbank forecast workbooks and Norges Bank’s release-specific charts and annexes. Original source links and archived file fingerprints are recorded in the [bank source register](sources/bank_sources.csv). The [data dictionary](DATA-DICTIONARY.md) documents country-specific definitions, vintage timing, missingness and the April 2020 New Zealand GDP provenance limitation.

- [Reserve Bank of New Zealand monetary policy decisions and statements](https://www.rbnz.govt.nz/monetary-policy/monetary-policy-decisions)
- [Sveriges Riksbank forecasts and outcomes](https://www.riksbank.se/en-gb/statistics/macro-indicators/forecasts-and-outcomes/)
- [Norges Bank monetary policy reports](https://www.norges-bank.no/en/news-events/publications/Monetary-Policy-Report/)

When using these data, cite the relevant central bank archives and identify the repository version or Git commit. Suggested dataset citation: **Susnjak, T. (2026). *Central-bank policy-rate forecasts across vintages: New Zealand, Sweden and Norway* [Data set, 8 December 2026 snapshot].**
