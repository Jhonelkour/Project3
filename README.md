# Project3 — Police Traffic Stops Analysis

Short analysis of a police traffic stops dataset using a Jupyter notebook. The project explores cleaning, basic aggregation, and simple visualizations to answer questions about stops (e.g., who is searched more often, speeding by gender, mean stop duration, and age distributions per violation).

## Files in this repository
- `Project3.ipynb` — Jupyter notebook with the full exploratory analysis and code (primary work file).
- `Police_Data.csv` — Dataset used by the notebook (do not share if it contains private data).

## Overview of the analysis
- Data loading and initial inspection: `df.head()`, `df.info()`, `df.shape`.
- Removed a mostly-empty column (`country_name`).
- Investigated speeding stops and compared counts by `driver_gender`.
- Explored whether gender affects search rates (`search_conducted`).
- Converted `stop_duration` textual ranges into numeric minute estimates and computed the mean.
- Compared age distributions per `violation` using groupby and descriptive statistics (`df.groupby('violation').driver_age.describe()`).

## Requirements
- Python 3.8+ recommended.
- Key Python packages: pandas, numpy, matplotlib, seaborn, jupyter

You can install the minimum dependencies with pip.

## Quick setup (PowerShell)
```powershell
# create a virtual environment
python -m venv .venv
# activate it in PowerShell
.\.venv\Scripts\Activate.ps1
# install required packages
pip install pandas numpy matplotlib seaborn jupyter
```

## How to run
1. Place `Police_Data.csv` in the same folder as `Project3.ipynb` (it already is in this repository).
2. Start Jupyter and open the notebook:

```powershell
jupyter notebook Project3.ipynb
```

Follow the notebook cells in order. The notebook contains sections for data cleaning, aggregation, and conversions (for example mapping `stop_duration` values to approximate minutes before computing the mean).

## Notes & suggestions (next steps)
- Add a `requirements.txt` to pin exact package versions used for reproducibility (I can generate one from your environment if you want).
- Add visualizations (histograms, boxplots, violin plots) to better compare age distributions by violation.
- Add handling for missing values and a small data validation step to document assumptions (e.g., how `stop_duration` mapping was chosen).
- If the dataset contains sensitive information, consider anonymizing or removing PII before sharing.

## License & attribution
This repository does not include an explicit license. If you want to make this project public, tell me which license you'd like and I can add a LICENSE file.

---
If you'd like, I can also:
- create a `requirements.txt` or `environment.yml` for reproducibility,
- add a short set of visualizations to the notebook,
- or tidy up the notebook into a clean, reproducible analysis script.

Request next step or say which of the above you'd like me to do.
