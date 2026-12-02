# Chicago Traffic Crashes — Programming for Data Science

Group final project. The instructor has approved the dataset and a smaller selection of its rows. The exact analysis methods and division of work are still being agreed by the team.

## Proposed data source

[City of Chicago — Traffic Crashes: Crashes](https://data.cityofchicago.org/Transportation/Traffic-Crashes-Crashes/85ca-t3if/about_data)

The current [`dataset.csv`](dataset.csv) is a 27,294-row extract with eight columns. It includes crashes dated January 2022 through December 2025 whose `crash_record_id` begins with `0`. It was exported through the City's CSV API with those date and ID filters, rather than downloading the full million-row dataset. This is a fixed ID-filtered subset, not a statistically proven random sample or a complete count of Chicago crashes.

The file already has one row per crash, no duplicate IDs, and all 48 months. It has 289 rows with missing coordinates, two additional rows with coordinates at `(0, 0)`, and 63 rows with missing `injuries_total`. Keep these rows for analyses that do not need those values. For a map, use only plausible Chicago coordinates; for an injury map, also require a known `injuries_total > 0`. Keep `UNKNOWN` category values distinct from blank cells.

This repository will contain the analysis notebook, dashboard evidence, slides, and instructions to reproduce the results. Any future large raw downloads belong in `data/raw/`, which is ignored by Git.

## Project requirements to plan for

- Describe and explore the dataset, including dimensions, column types, missing values, and value ranges.
- Produce and explain four results: grouping, frequent pattern mining, forecasting, and spatial clustering.
- Show the results in a dashboard with team names and the dataset name.
- Put documented analysis methods in functions called from `main()`.
- Submit a runnable notebook and PDF presentation; provide evidence that the dashboard works.

## Reproducibility

Setup and run instructions will be added when the group agrees on the tools. The notebook should read `dataset.csv` from the repository and explain the selection and analysis-specific exclusions above.
