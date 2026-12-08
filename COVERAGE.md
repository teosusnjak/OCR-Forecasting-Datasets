# Coverage and release checks

This snapshot was checked against the New Zealand study workbook, the frozen domestic analysis inputs and the corrected Nordic verification archive used for the manuscript. The counts below distinguish available measurements from genuinely empty cells.

## Forecast coverage by series

| Country | Vintage–quarter rows | Ordinary policy rate | Other rate path | GDP growth | Output gap | Unemployment | Headline CPI | CPIF or CPI-ATE |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| New Zealand | 945 | 442 | 87 | 745 | 684 | 471 | 866 | — |
| Sweden | 1,371 | 1,371 | — | — | 1,371 | 1,371 | 1,370 | 1,294 |
| Norway | 910 | 910 | — | — | 897 | 629 | 897 | 772 |

Counts are populated cells. A dash denotes a series outside that country’s study inputs. The Nordic study used output gaps for activity. New Zealand’s separate GDP-growth series supplies the descriptive appendix figure. A row is retained when a macro series is available even if the NZ rate path is missing. Nordic rows follow the original panel’s requirement for a published policy-rate projection.

## What was reconciled

| Area | Verification |
|---|---|
| NZ workbook | Every one of the **3,295 populated vintage cells** and **519 historical values** on the five study sheets was located independently by workbook header and target quarter and compared with the public tables. The sets of nonempty keys were also compared to detect spurious values. |
| Nordic panels | All **1,371 Swedish and 910 Norwegian records** were compared with the files inside the edition archive identified by SHA-256 in the [snapshot register](sources/study_snapshots.csv). Checks covered all 16 source fields, including both outcome definitions, release-day rates, missing forecasts and quarter-end dates. All **43 recovered Norwegian values** were reconciled to the corrected panel. |
| Actual policy rates | Reconstructed all **277 complete quarterly means and quarter-end rates** from the observation and decision series included in the repository. The Nordic means agree to the source panels’ eight-decimal precision. |
| Data for Figures 1 and 2 | Compared all **442 release–quarter path values** from 34 vintages, the **38** plotted realised quarterly means and all **250** percentile values (five per quarter across 50 target quarters) with the original figure data. |
| Domestic model inputs | Matched the **312** macro-complete NZ cases by vintage and target, including inflation, output gap, unemployment, origin rate, published rate and both outcome definitions. The ten candidate gain series reproduce from the archived forecasts on the 49 common selection cases. |
| External medium-horizon samples | The source inputs yield **306** mature Swedish and **198** mature Norwegian rate cases, of which **306** and **128** respectively have consecutive complete predictors through the target. Recorded training eligibility subsequently yields **273** and **102** scored cases. |
| Reported forecasts | Reconciled the **429 scored** and **24 pending** primary medium-horizon records, including the archived benchmark and model fields. Checked the New Zealand 43 improved cases and the headline gains for all three countries. The archive also contains 3,182 Nordic all-horizon records across the pooled and separate designs. |
| Appendix and sensitivity data | Compared the **3,012** medium-horizon sensitivity records, **1,000** dated portable-rule calibration records, **1,482** NZ candidate and target-sensitivity records, and **337** Swedish long-horizon benchmark records with their frozen sources. These counts span multiple specifications and cannot be interpreted as independent forecast counts. |
| Notebook and release files | Ran the Jupyter notebook from a separate folder containing only release inputs. Both figures were generated from CSV and inspected. The [checksum list](checksums.sha256) covers every distributed CSV. |

## Limits of coverage

The release reproduces the study snapshot. The Nordic sources have uneven historical coverage, most notably Norwegian registered unemployment. Forecasts after the outcome cutoff retain blank outcomes. New Zealand’s April 2020 GDP-only column matches the compiled workbook, but an independent release workbook was not identified. Readers who require a direct bank-workbook trail for every NZ vintage can exclude `NZ / 2020-04`. It does not enter the ordinary OCR paths or the NZ model sample.

The underlying bank publications are identified in the [source register](sources/bank_sources.csv). The CSV files contain the observations used in the study. The saved case tables allow readers to trace reported results; re-estimating the research models is outside the scope of the introductory notebook.
