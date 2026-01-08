# Project3 — Police Traffic Stops Analysis

Exploratory analysis of a police traffic stops dataset. The notebook walks through light cleaning, aggregations, and simple transformations to answer questions about who gets stopped, searched, and how long stops take.

## Repository contents
- `Project3.ipynb`: main notebook with all code and outputs
- `Police_Data.csv`: source dataset used by the notebook

## What the notebook does
- Load and inspect data shape and schema (`df.head()`, `df.info()`, `df.shape`).
- Drop an all-missing column (`country_name`) and remove remaining null rows.
- Examine speeding stops and compare counts by `driver_gender`.
- Check whether search rates differ by gender via `search_conducted` aggregation.
- Map `stop_duration` buckets (`0-15 Min`, `16-30 Min`, `30+ Min`) to approximate minutes to compute the mean stop length.
- Describe age distributions per `violation` using `groupby` and `describe()`.

## Requirements
- Python 3.8+
- Packages: pandas, numpy, matplotlib, seaborn, jupyter

Install the basics with pip:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install pandas numpy matplotlib seaborn jupyter
```

## How to run the notebook
1. Keep `Police_Data.csv` in the same folder as `Project3.ipynb`.
2. Launch Jupyter from this directory:

```powershell
jupyter notebook Project3.ipynb
```

3. Run cells top-to-bottom to reproduce the analysis and outputs.

## Ideas for improvement
- Add plots (e.g., box/violin plots) for age by violation and bar charts for gender comparisons.
- Document the rationale for `stop_duration` minute mapping and consider alternative encodings.
- Add a `requirements.txt` for reproducibility.
- Include data checks for outliers or unexpected categories (e.g., new `violation` values).

## License
No license specified yet. Tell me your preferred license and I can add it.
