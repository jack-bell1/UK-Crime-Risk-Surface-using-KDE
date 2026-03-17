# Rockbourne — Crime Data Project

TL;DR
-----
This repository collects, preprocesses, and analyses UK street-level crime data to produce cross-sectional, geospatial, and time-series datasets and accompanying exploratory notebooks and reports. Use the notebooks in `notebooks/` for EDA, the preprocessing notebook `preprocessing/data_processing.ipynb` to rebuild processed data, and the `data/processed/` folders as the canonical outputs.

Quick links
-----------
- Docs: [docs/notes.md](docs/notes.md)
- Statement of work: [docs/statement_of_work.md](docs/statement_of_work.md)
- Preprocessing notebook: [preprocessing/data_processing.ipynb](preprocessing/data_processing.ipynb)
- Example processed file: [data/processed/cross-section/cambridgeshire-street_cross-section.csv](data/processed/cross-section/cambridgeshire-street_cross-section.csv)

Project overview
----------------
Purpose: clean, merge and analyse raw street-level crime files into well-documented processed datasets that support exploratory analysis, geospatial mapping and time-series modelling.

Key outputs
- Cross-sectional datasets per region: `data/processed/cross-section/`
- Geospatial datasets per region: `data/processed/geospatial/`
- Time-series datasets per region: `data/processed/time-series/`

Repository layout
-----------------
- `data/raw/` — original raw data dumps (keep immutable)
- `data/processed/` — cleaned, published outputs (cross-section, geospatial, time-series)
- `preprocessing/` — notebooks and scripts used to build processed data; primary entry: [preprocessing/data_processing.ipynb](preprocessing/data_processing.ipynb)
- `notebooks/` — EDA and analysis notebooks grouped by approach (`EDA/cross-sectional/`, `EDA/geo-spatial/`, `EDA/time_series/`)
- `docs/` — project notes and the statement of work
- `report/` — generated reports and figures

Prerequisites
-------------
- Python 3.10+ recommended
- Git (to manage code and pull updates)
- JupyterLab or Jupyter Notebook for running notebooks

Quick start — Windows PowerShell
--------------------------------
1. Create and activate a virtual environment:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -U pip
```

2. Install dependencies (if a `requirements.txt` exists):

```powershell
pip install -r requirements.txt
```

If no `requirements.txt` is present, install the essentials:

```powershell
pip install pandas geopandas jupyterlab notebook matplotlib seaborn
```

3. Start JupyterLab and open the preprocessing notebook:

```powershell
jupyter lab
```

Open [preprocessing/data_processing.ipynb](preprocessing/data_processing.ipynb) and run cells top-to-bottom to recreate processed outputs.

Notes on running: for long-running geospatial merges, ensure enough RAM is available and consider using a subset of the data while iterating.

Where to look for help
----------------------
- Start in the project docs: [docs/notes.md](docs/notes.md) and [docs/statement_of_work.md](docs/statement_of_work.md)
- Inspect the preprocessing notebook for the canonical workflow: [preprocessing/data_processing.ipynb](preprocessing/data_processing.ipynb)
- Check the `notebooks/` folder for example analyses and figure generation
- Open an issue (or contact the project owner) when you encounter reproducibility problems or missing data

Contributing
------------
- Create an issue describing the change or bug.
- Fork and implement your changes on a feature branch.
- Keep changes scoped and include short tests or a reproducible notebook cell when possible.

Maintenance & provenance
------------------------
- Keep `data/raw/` unchanged once ingested; store provenance notes in `docs/`.
- Tag releases in Git when processed data is updated so downstream consumers can pin versions.

Acknowledgements & license
--------------------------
See `docs/statement_of_work.md` for project scope and credits. No license file is included in this repository — add one if you plan to redistribute outputs.

If you'd like, I can also:
- generate a `requirements.txt` from the notebooks used here
- add a short CONTRIBUTING.md with PR/issue templates

