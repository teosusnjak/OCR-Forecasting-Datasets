# Data dictionary and study samples

Use [forecast_panel.csv](data/forecast_panel.csv) as the starting point. It contains one row for every country, vintage and target quarter with a retained forecast or workbook value. This is an **unbalanced panel**. Each release contributes only the quarters and series available in the study. A blank CSV field means missing or inapplicable; a recorded zero is a value.

## Keys and timing

| Field | Interpretation |
|---|---|
| `country` | `NZ` = New Zealand, `SE` = Sweden, `NO` = Norway. Files named for a single country may omit the country column. |
| `vintage` | Forecast origin. For NZ, `YYYY-MM` is the workbook vintage month. For SE and NO, `YYYY-MM-DD` is the publication date. Read as text to preserve precision. |
| `target_quarter` | Calendar quarter in `YYYYQn` format. In the NZ source workbook the same quarter is represented by the first day of March, June, September or December. |
| `horizon` | One plus the difference in calendar quarters between target and origin. Step 1 is the release quarter, steps 4–6 are three to five quarters ahead (9–15 months), and step 13 is three years ahead. A few NZ macro series include a preceding-quarter estimate (step 0) or a fourteenth step. |

To attach the rate known at origin, join [vintages.csv](data/vintages.csv) on country and vintage. Its additional fields are `vintage_precision` (month or day), `vintage_code` (original NZ label, e.g. `Nov16`), `origin_rate` (%) and `origin_rate_reference_date` (ISO date used to look up the rate). In NZ the study used the first recorded OCR decision in the vintage month, or the rate prevailing on the first day of that month when no decision was recorded. The reference date is a rate-lookup convention. It does not establish the exact NZ publication day. For both Nordic countries the origin rate is the rate in force on the publication day.

To attach realised outcomes, left-join [quarterly_outcomes.csv](data/quarterly_outcomes.csv) on country and target quarter. Preserve rows that lack a mature outcome. An outcome attached for evaluation becomes available only after the observation period. When constructing training samples, use the cutoff appropriate to the release.

## Published projections

The fields below belong to [forecast_panel.csv](data/forecast_panel.csv). For interest rates, inflation, GDP growth and unemployment, values are percentages. The output gap is expressed as a percentage of potential output. Distances between rate levels are percentage points (pp); one pp equals 100 basis points (bp).

| Field | Definition |
|---|---|
| `rate_path_type` | Classification of the rate value in this row. See the NZ table below. |
| `policy_rate_projection` | Ordinary published quarterly policy-rate projection. NZ rows with quarantined or proxy values have a blank here. |
| `alternative_rate_path` | The original NZ workbook rate value for legacy, ambiguous or unconstrained paths. Interpret using `rate_path_type` before using it. |
| `gdp_growth` | Annual real GDP growth as recorded in NZ sheet `GDPa`. Used for descriptive comparisons. |
| `output_gap` | NZ output gap (`GAPa`), Swedish GDP gap, or Norwegian mainland output gap. |
| `unemployment` | Unemployment rate. NZ uses `UNEMP`, Sweden uses survey unemployment and Norway uses registered unemployment. |
| `headline_inflation` | Annual headline CPI inflation. NZ uses `CPIa`. |
| `underlying_inflation` | Swedish CPIF (CPI with a fixed mortgage interest rate) or Norwegian CPI-ATE (adjusted for tax changes and excluding energy). The NZ workbook supplies headline CPI. |
| `target_inflation` | Projected inflation on the measure targeted at release. |
| `target_inflation_measure` | CPI for NZ and NO. In SE this switches from CPI to CPIF for releases on or after 7 September 2017. |
| `inflation_target_pct` | Numerical reference target. NZ uses the 2% midpoint, SE uses 2%, and NO changes from 2.5% to 2% for releases on or after 2 March 2018. |

### New Zealand

The five populated study sheets in `OCR_forecasting_data.xlsx` are `OCRq`, `GDPa`, `GAPa`, `UNEMP` and `CPIa`. The public panel retains every populated vintage cell in those five series, including macro series available without a matching rate projection. Workbook historical columns appear in the outcomes table. Blanks in earlier releases reflect uneven source coverage. In particular, the GDP-only `Apr20` column is preserved as supplied. A separate publication workbook for that column could not be identified in the study archive.

| Rate path class | Vintages with a rate value | Rows | Use |
|---|---:|---:|---|
| `ordinary` | 34 | 442 | Published OCR paths in Figures 1 and 2 |
| `legacy_short_rate` | 3 | 39 | Dec 2014, Dec 2015 and Aug 2016. Earlier short-rate or bank-bill material is quarantined. |
| `ambiguous_lower_bound` | 2 | 26 | Lower-bound-era values with uncertain interpretation |
| `unconstrained` | 2 | 22 | Unconstrained or counterfactual paths |
| `no_rate_value` | — | 416 | One or more macro series are present, with no rate value for that release–quarter pair. |

The [classification register](sources/nz_rate_classification.csv) gives the source sheet, label, series identifier where available, transformation and confidence for each of the 41 vintages with recorded rate values. The [bank source register](sources/bank_sources.csv) records workbook names and fingerprints. Figure 1 includes future path segments. Restricting to rows with a realised rate would drop 78 of its 442 projections. The two figures use 38 realised quarterly averages from 2016 Q4 to 2026 Q1. For Figure 2 the percentiles use linear interpolation across the available projections at each target quarter.

### Sweden and Norway

Both Nordic panels keep release–quarter pairs carrying a published policy-rate projection. They cover steps 1–13 where the bank published a path. Distinct releases within one calendar quarter remain distinct. No gaps in macro series are filled across releases.

- **Sweden.** The Riksbank archive series are SEQRATENAYNA (rate), SEQGDPGAPYSA (gap), SEQLABUEASA (unemployment), SEMCPINAYNA (CPI) and SEMCPIFNAYNA (CPIF). Quarterly inflation is the arithmetic mean of three monthly annual inflation rates in the same vintage. Release-quarter inflation may include months already observed. The April 2008 CPI archive cutoff was checked against the contemporaneous chart, which identified March as the last observed month.
- **Norway.** The source tables and charts use release-specific headers. The [column map](sources/norway_workbook_columns.csv) identifies each workbook, release, field, sheet, zero-based header-row and column positions, and printed label. The five map codes are `rate`, `gap`, `unemp`, `headline` and `core`. The final verified edition recovered 36 quarterly CPI-ATE cells and seven registered-unemployment cells. Each addition is indexed by release, target quarter, field and value in the [cell ledger](sources/norway_recovered_cells.csv). The [monthly supplement](sources/norway_unemployment_supplement.csv) separates the observed and projected months transcribed from report tables and provides the page URL. [Early report sources](sources/norway_early_reports.csv) identify the checked report snapshots. Qualitative statements and annual unemployment projections do not substitute for missing quarterly forecasts.

## Realised series and underlying observations

In [quarterly_outcomes.csv](data/quarterly_outcomes.csv), `realised_rate` is the arithmetic mean of the rate in force on **every calendar day** of a complete quarter. `quarter_end_rate` is the rate on the last day. `workbook_quarter_end_rate` preserves the NZ workbook’s historical `OCRq.actual` value separately. The other four NZ outcome fields are the historical or later-estimate columns for the named macro series. They have series-specific cutoffs and may reflect revisions. They are inappropriate as predictors available at earlier releases.

The NZ average-rate series spans 2000 Q1–2026 Q1. Complete-quarter averages of the Nordic effective rates span 2005 Q2–2026 Q3. The underlying daily archives begin partway through the first quarter of 2005 and end before the last quarter of 2026 is complete.

[policy_rate_history.csv](data/policy_rate_history.csv) contains `country`, `series`, `date` and `rate` (%). NZ `ocr_decision` records changes and holds. For SE and NO, `effective_policy_rate` records the policy rate from the bank’s observation series. Carry the last observation forward over non-observation days to form the daily rate. Norway’s `announced_policy_rate` is a separate sensitivity series covering 283 published decisions. An announcement date and the date a new rate takes effect can differ.

## Data underlying the study comparisons

These are frozen numerical records. Readers can inspect samples, recompute descriptive statistics and compare errors directly. Each forecast level and Taylor signal is given as a percentage. Forecast corrections and gains are differences in percentage points unless a name explicitly specifies basis points.

| File | Grain and fields |
|---|---|
| [Medium-horizon forecasts](study/medium_horizon_forecasts.csv) | One country–vintage–target row per scored case. `published_rate`, `origin_rate` and `realised_rate` define its benchmarks and outcome. `portable_taylor_signal` is the portable model’s rule-implied input. `training_cases` and `training_vintages` count the eligible history. `rate_only`, `rate_and_macro`, `portable` and `nz_mandate_specific` are archived forecast levels. The last applies only to NZ. |
| [NZ Taylor inputs](study/nz_taylor_inputs.csv) | The 312 macro-complete domestic model rows. `taylor_rule_ocr` and `dual_mandate_taylor_rule_ocr` are baseline rule-implied rates. Their `smoothed_` variants allow gradual adjustment. `regime` and `active_rule_type` identify the mandate period and active rule. `calibration_status` records fallback or estimated settings, `calibration_n` and `calibration_vintages` count calibration observations and releases, and `calibration_mae` is the archived calibration error. `transition_position` indexes the active transition. `linear_bridge_weight` and `inertial_bridge_weight` weight the **active rule**. For a weight on the dual rule after the return to the single mandate, use one minus the active-rule weight. `canonical_signal`, `dual_signal`, `hard_switch_signal`, `linear_bridge_signal` and `inertial_bridge_signal` are the stored real-time alternatives. |
| [NZ comparator forecasts](study/nz_comparator_forecasts.csv) | One case per `comparison`, `panel` and `model`. Benchmark panels A and B contain 54 and 49 distinct forecast cases respectively; the latter is the common candidate sample. Matched ablations have their own named panel. `published_rate`, `realised_rate` and `prediction` are levels. `raw_residual` is the proposed adjustment before shrinkage or clipping, `correction` is the applied change and `training_cases` counts training rows where recorded. |
| [NZ candidate gains](study/nz_candidate_gains.csv) | One row per common case, with one column per archived candidate specification. Each cell equals the published path’s absolute error less the candidate’s absolute error in pp. Positive values favour the candidate. The 49 rows span 18 releases. |
| [NZ Taylor benchmark forecasts](study/nz_taylor_benchmark_forecasts.csv) | One row per vintage, target, `calibration` and `model`. `pooled_medium` and `short_horizon` identify the calibration samples. `prediction` is the forecast level for comparison with the published and realised rates. |
| [Nordic horizon forecasts](study/nordic_horizon_forecasts.csv) | One country–vintage–target row per `design`. `single_step` fits one horizon at a time; `three_step` pools the indicated `training_band`. `training_cases`, `training_vintages`, `training_cases_same_horizon` and `latest_training_target` describe the historical support. `published_rate`, `realised_rate` and `portable` are levels. The 3,182 rows include 312 with pending outcomes. Select a single design before counting cases. |
| [Swedish literature comparison](study/swedish_rmse_comparison.csv) | One row per forecast lead in months. `cases` counts eligible Riksbank forecasts with targets through March 2019. `published_bank_rmse` and `published_unchanged_rmse` are the values reported by Nordström (2020). The corresponding `archive_` fields are reconstructed from the study archive, in pp. [Original article](https://doi.org/10.1111/ecno.12167) |

The primary panel permits missing inputs. The portable comparison required continuous predictor coverage from origin to target, mature outcomes for training, and a minimum training history. For the paper’s common-release comparison, group by release **quarter** and horizon after selecting scored cases and account for multiple releases. These restrictions matter when comparing sample sizes or country averages.

### Additional case records for the appendices and sensitivity checks

The [pending medium-horizon cases](study/pending_medium_horizon_forecasts.csv) preserve the 24 Nordic forecasts awaiting outcomes at the cutoff. They use the same definitions as the scored primary cases. Across these files, `projected_change` is the published path minus the origin rate, `inflation_input` is the projected inflation series for the specification, and `evaluation_target` is the rate used to evaluate it. `multiplier_coefficient` is the fitted change multiplier; `multiplier` and `bounded_multiplier` are the resulting forecast levels. `ridge` is the matched ridge forecast. Columns ending in `_raw` are model residual adjustments before shrinkage and clipping. The published rate itself is the unadjusted benchmark and the origin rate is the persistence benchmark.

| File | Contents and interpretation |
|---|---|
| [Medium-horizon sensitivity cases](study/medium_horizon_sensitivities.csv) | 3,012 records keyed by country, vintage, target and specification. The variants replace the outcome with the quarter-end rate, change the neutral real rate to 0% or 2%, use underlying inflation, or use only the rate archive. Additional checks substitute a release-quarter projection or the announced Norwegian rate for the origin rate, or omit the disputed April 2008 Swedish release. Variant-specific inputs and targets are recorded on the row. |
| [Portable rule calibration by vintage](study/portable_rule_calibration.csv) | Saved settings supplying the portable Taylor signal across countries and specifications. `a` is the inflation-gap weight, `c` the output-gap weight and `rho` the coefficient on the preceding rate. The log records eligibility counts (`n_short`, `n_short_releases`), fallback or tuned status, the selected grid index and the eligible short-horizon case IDs. Each space-separated ID is a source release date followed by a slash and the horizon. NZ's day 01 represents its month convention. |
| [NZ rule calibration by vintage](study/nz_rule_calibration.csv) | The 30 domestic calibration records underlying the NZ Taylor inputs. The `active_` fields give the regime, neutral rate, targets, response weights and smoothing in force. The calibration counts identify the available observations overall and separately for the single- and dual-mandate rules. |
| [NZ candidate and target-sensitivity cases](study/nz_candidate_forecasts.csv) | Dated candidate-level records from the original selection exercise and the two target-definition runs. The `design` column distinguishes those exercises, `protocol`, `candidate`, `family` and `scope` preserve the archived model labels, and `training_cases` gives the number of eligible observations. `evaluation_target` selects the quarterly average or end-of-quarter outcome. `prediction` is the forecast level, `correction` is its adjustment to the published path, and `error` is the archived signed forecast error. Rows with insufficient training retain their recorded blanks. |
| [Swedish long-horizon benchmarks](study/swedish_long_horizon_forecasts.csv) | 337 release–quarter records at steps 10–13. The published, rate-only, macro and portable forecast levels preserve the matched comparison used to interpret the longer-horizon results. Pending outcomes are blank. |

## Provenance and integrity

[bank_sources.csv](sources/bank_sources.csv) records the bank, vintage where identifiable, original archive filename, source and release URLs, snapshot SHA-256, and verification status. For NZ it points to the decision archive as a landing page. In the Nordic register, release workbooks generally have direct download links. Files listed under archive names are external sources of the CSV extracts. The [study snapshot register](sources/study_snapshots.csv) identifies the frozen numerical inputs and original-workspace paths used in preparation; those paths serve as lineage identifiers.

[checksums.sha256](checksums.sha256) covers all CSV files in `data/`, `study/` and `sources/`. Its digests apply to the UTF-8 files with LF line endings distributed here. The notebook verifies them before reading the panel. The published dataset is a fixed study snapshot; later bank publications and revisions can differ.
