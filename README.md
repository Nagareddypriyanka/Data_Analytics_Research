# Promised but Not Verifiable? Metadata Quality and Update Timeliness on Ireland’s National Open Data Portal

MSc Computing (Human-Centred AI), TU Dublin. AIML H1003 Data Analytics, CA2 research paper.
Author: Priyanka Nagareddy (A00082677)

## Research question
On data.gov.ie, to what extent can datasets be checked against their declared update frequency, and which
characteristics (metadata completeness, publisher, publishing route, format) predict whether a dataset is
checkable and, where checkable, kept up to date?

- **H1:** publishing route is associated with whether a dataset is checkable.
- **H2:** among checkable datasets, metadata completeness is not associated with lateness.

The analysis plan was written at the top of `04_Analysis.ipynb` and committed before the tests were run.

## Data
Official metadata of all datasets on data.gov.ie, Ireland's national open data portal,
retrieved through its public CKAN API (`https://data.gov.ie/api/3/action/package_search`).
Each pull is saved with its date in `data/raw/`, so the analysis always uses a fixed snapshot.
The main analysis uses the pull of 18 December 2026 (`datagovie_raw_2026-12-18.json`, 23,109 records).
Unit of observation: one dataset.

The raw and processed data files are not stored in this repository (see `.gitignore`); running
`01_Data_Pull.ipynb` downloads a new snapshot. Results from a later pull may differ because the portal changes.

## Folder structure
| Folder | Contents |
|---|---|
| `notebooks/` | Analysis notebooks, run in numbered order |
| `data/raw/` | Raw API downloads (JSON), one file per pull date |
| `data/processed/` | Cleaned tables used in the analysis (CSV) |
| `results/figures/` | Figures used in the paper |
| `results/tables/` | Tables used in the paper |

## Notebooks
| Notebook | Step |
|---|---|
| `01_Data_Pull.ipynb` | Download the metadata of every dataset from the CKAN API and save it |
| `02_Clean_Data.ipynb` | Remove duplicates (287, seven-field rule), choose the `updated` date, build route, checkable flag, staleness, overdue ratio and completeness, and save the clean table (22,822 datasets) |
| `03_EDA.ipynb` | Exploratory analysis: funnel, routes, publishers, frequencies, completeness, on-time rate, lateness, and the Met Éireann spike |
| `04_Analysis.ipynb` | File-date check (server Last-Modified vs portal date), chi-square + Cramér's V (H1), Mann-Whitney, Spearman and clustered regression (H2), bootstrap confidence intervals, robustness checks, and added checks (file format; H2 without Met Éireann; logistic regression on late; made-on-request upper bound) |
| `05_Validation.ipynb` | Confirms no frequency or date information is missed (all fields, CKAN extras and resource fields searched); CSO update recency; usage data (the `views` field is 0 for every dataset) |
| `06_Second_Snapshot.ipynb` | Applies the same rules to the second snapshot (28 December 2026): stability of the main results, observed updates in the fair sample, and `metadata_modified` re-stamping |

## Main results (18 December 2026 snapshot)
| Result | Value |
|---|---|
| Datasets after cleaning | 22,822 |
| Checkable (fixed frequency + usable date) | 2,056 (9.0%) |
| Fair sample (checkable, excluding finished-year titles) | 504 |
| On-time rate, portal `updated` date | 0.317 (publisher bootstrap 95% CI 0.14–0.53) |
| On-time rate, latest of portal and file date | 0.496 |
| On-time rate, `metadata_modified` instead | 0.627 |
| H1: route vs checkable | Cramér's V = 0.632 (0.277 without Tusla), p < 0.001 |
| H2: completeness in regression on log overdue ratio | −0.09, p = 0.68 (not associated); without Met Éireann −0.34, p = 0.041 |
| H2 logistic check (late yes/no) | odds ratio 0.93, p = 0.87; without Met Éireann 0.80, p = 0.59 |
| Format vs checkable (added check) | Cramér's V = 0.065 (0.015 without Tusla) |
| Second snapshot (28 December 2026) | 22,831 datasets, 9.0% checkable, fair sample 503, on-time rate 0.312; `metadata_modified` changed for 3,634 records without a new `updated` date |

## How to run
```bash
pip install -r requirements.txt
jupyter notebook
```
Open the notebooks in `notebooks/` and run them in order. Notebook 04 contacts the data files' web servers
once (about 5–10 minutes) and saves the results to `data/processed/file_dates.csv`; later runs reuse that file.
