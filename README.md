# Promised but Not Updated? Metadata Quality and Data Freshness on data.gov.ie

MSc Computing (Human-Centred AI), TU Dublin. AIML H1003 Data Analytics, CA2 research paper.
Author: Priyanka Nagareddy (A00082677)

## Research question
On data.gov.ie, which dataset characteristics (metadata completeness, publisher, publishing route and format)
predict whether a dataset is kept up to date with its declared update frequency?

## Data
Official metadata of all datasets on data.gov.ie, Ireland's national open data portal,
retrieved through its public CKAN API (`https://data.gov.ie/api/3/action/package_search`).
Each pull is saved with its date in `data/raw/` (for example `datagovie_raw_2026-12-17.json`), so the
analysis always uses a fixed snapshot. Unit of observation: one dataset.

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
| `02_Clean_Data.ipynb` | Build the analysis table (route, checkable flag, staleness, completeness) and the auditability funnel |

## How to run
```bash
pip install -r requirements.txt
jupyter notebook
```
Open the notebooks in `notebooks/` and run them in order.
