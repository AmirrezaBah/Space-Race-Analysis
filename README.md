# Space Race Analysis (1957–2020)

Exploratory data analysis of historical space mission records using Python, pandas,
Matplotlib and Plotly. The project examines launch activity, mission outcomes,
reported prices, organisational leadership, launch geography and the Cold War.

## Dataset

The analysis uses [`All Space Missions from 1957`](https://www.kaggle.com/datasets/agirlcoding/all-space-missions-from-1957),
attributed to a scrape of [Next Spaceflight](https://nextspaceflight.com/launches/past/).
The recovered `Space_Corrected.csv` matches the original notebook's schema after
renaming, its 4,324-row data report, displayed initial rows and duplicate record.
The exact original `mission_launches.csv` is unavailable, so byte-for-byte identity
cannot be established.

Download the CSV from Kaggle and place it in `data/Space_Corrected.csv`. See
[data/README.md](data/README.md) for the expected file fingerprint and provenance.

## Analysis

- Schema validation, duplicate removal and missing-value assessment.
- Organisation rankings, rocket status and mission outcomes.
- Location-based counts, failure maps and a hierarchical sunburst chart.
- Reported price distribution, partial totals and means by organisation.
- Annual and monthly activity, rolling averages and price coverage.
- Cold War launch-location comparison with a common end date.
- Annual and cumulative leaders, including success-only comparisons.

## Selected findings

| Metric | Value |
|---|---:|
| Raw records | 4,324 |
| Clean records | 4,323 |
| Organisations | 56 |
| Successful events | 3,878 (89.7%) |
| Strict failures | 339 (7.8%) |
| Known prices | 963 (22.3%) |
| Highest reported price | USD 5,000 million |
| Peak month | December 1971 (18 records) |
| USSR location proxy through 26 December 1991 | 1,770 |
| USA location proxy through 26 December 1991 | 662 |

## Reproduce the analysis

Tested with Python 3.13.5. From the repository root, create a virtual environment:

```bash
python -m venv .venv
```

Activate it (`source .venv/bin/activate` on macOS/Linux, or
`.venv\\Scripts\\Activate.ps1` in Windows PowerShell), then run:

```bash
python -m pip install -r requirements.txt
python -m jupyterlab
```

Open `Space_Race_Analysis.ipynb` and select **Run All Cells**.
To execute the notebook non-interactively in place:

```bash
python -m jupyter nbconvert --to notebook --execute --inplace --ExecutePreprocessor.timeout=120 Space_Race_Analysis.ipynb
```

The committed notebook contains freshly executed outputs. Static charts and tables
are included; interactive Plotly charts require a compatible notebook viewer.
Geographic maps may need network access to load map geometry.

## Methodological limitations

Counts refer to dataset records, including prelaunch failures, rather than a
complete or verified orbital-launch catalogue. Rocket status is counted per event.
The dataset spans 4 October 1957 to 7 August 2020; boundary years are incomplete.
Locations are not operator nationalities; historical country labels and offshore
sites are handled explicitly. The USSR and USA totals are location proxies, not
exhaustive national totals. Prices are nominal USD millions as interpreted in
the original analysis; missing prices are not zero and reported sums are not
actual budgets. This is descriptive analysis, not a causal or predictive study.

## Repository layout

```text
Space_Race_Analysis.ipynb  # Executed analysis
requirements.txt         # Reproduction environment
data/
    README.md            # Dataset source and fingerprint
    Space_Corrected.csv  # Download separately
.gitignore
```
