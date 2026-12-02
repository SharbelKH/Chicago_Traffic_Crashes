# Chicago Traffic Crashes — Programming for Data Science

Group final project. The instructor has approved the dataset and a smaller selection of its rows. The exact analysis methods and division of work are still being agreed by the team.

## Proposed data source

[City of Chicago — Traffic Crashes: Crashes](https://data.cityofchicago.org/Transportation/Traffic-Crashes-Crashes/85ca-t3if/about_data)

The current [`dataset.csv`](dataset.csv) is a 27,294-row extract with eight columns. It includes crashes dated January 2022 through December 2025 whose `crash_record_id` begins with `0`. It was exported through the City's CSV API with those date and ID filters, rather than downloading the full million-row dataset. This is a fixed ID-filtered subset, not a statistically proven random sample or a complete count of Chicago crashes.

The file already has one row per crash, no duplicate IDs, and all 48 months. It has 289 rows with missing coordinates, two additional rows with coordinates at `(0, 0)`, and 63 rows with missing `injuries_total`. Keep these rows for analyses that do not need those values. For a map, use only plausible Chicago coordinates; for an injury map, also require a known `injuries_total > 0`. Keep `UNKNOWN` category values distinct from blank cells.

This repository will contain the analysis notebook, dashboard evidence, slides, and instructions to reproduce the results. Any future large raw downloads belong in `data/raw/`, which is ignored by Git.

## Project requirements to plan for

Start with [`team_project_guide.ipynb`](team_project_guide.ipynb). It runs through Person 1, then Person 2, Person 3, and Person 4 in separate, continuous sections. Each instruction cell is followed by a small code template and a check or explanation prompt. The functions deliberately raise `NotImplementedError` until their owner implements them, and the final `main()` call is commented out. Work in personal copies; Person 4 assembles the reviewed sections at the end to avoid conflicting edits.

- Describe and explore the dataset, including dimensions, column types, missing values, and value ranges.
- Produce and explain four results: grouping, frequent pattern mining, forecasting, and spatial clustering.
- Show the results in a dashboard with team names and the dataset name.
- Put documented analysis methods in functions called from `main()`.
- Submit a runnable notebook and PDF presentation; provide evidence that the dashboard works.

## Reproducibility

Use the existing local `PF` virtual environment and install the package list:

```bash
source PF/bin/activate
python -m pip install -r requirements.txt
```

Open the repository folder in VS Code with the Python and Jupyter extensions installed. Open the `.ipynb` notebook and use **Select Kernel** (upper right) to choose `PF/bin/python`. VS Code notebooks need `ipykernel` in that environment; the JupyterLab app is unnecessary.

Each teammate should create their own local environment, for example `python3 -m venv .venv`, activate it (`source .venv/bin/activate` on macOS/Linux or `.venv\Scripts\Activate.ps1` in Windows PowerShell), and install from the same `requirements.txt`. Virtual environments are ignored by Git.

The notebook should read `dataset.csv` from the repository and explain the selection and analysis-specific exclusions above. A single HTML page of Plotly charts is enough for the planned dashboard, so Dash and GeoPandas are not needed for this version.
