# RFM Analysis (Online Retail)

A Jupyter notebook that cleans an online retail transactions dataset, explores sales
patterns, and segments customers with RFM (Recency, Frequency, Monetary) scoring. The
output is a set of customer groups — loyal, potential loyal, cost-conscious, high-value,
recent and inactive — plus the charts and tables behind each one.

## Quick start

1. Download `Online Retail Dataset.xlsx` from
   [Kaggle](https://www.kaggle.com/datasets/abhishekrp1517/online-retail-transactions-dataset)
   and put it next to the notebook.
2. Install the dependencies:

   ```bash
   python -m venv .venv
   pip install -r requirements.txt
   ```

3. Open `rfm-analysis.ipynb` and run the cells from the top.

The last section (product clustering with sentence embeddings and KMeans) needs the
optional ML packages and downloads a model on first run. You can skip it.

## What is in here

| Path | Purpose |
|---|---|
| `rfm-analysis.ipynb` | The whole analysis: cleaning, exploration, RFM scoring, segments, optional clustering. |
| `requirements.txt` | Python dependencies, core and optional. |
| `docs/` | Setup, usage, architecture and troubleshooting notes. |

## Docs

- [RFM analysis report](docs/rfm-report.md) — the written findings: methodology, every
  customer segment with its numbers, cross-sell patterns and recommendations.
- [Getting started](docs/getting-started.md) — dependencies and dataset setup.
- [Usage](docs/usage.md) — running the notebook and reading the segments.
- [Architecture](docs/architecture.md) — how the notebook is laid out and the data flow.
- [Troubleshooting](docs/troubleshooting.md) — the errors that actually come up.

## Data

The dataset is the Online Retail Transactions Dataset from Kaggle (Abhishek RP). Kaggle
lists the data files as © Original Authors and I could not find any further license
details, so treat it as reference material and check Kaggle's terms before reusing it.
The raw data is not in this repository.

## License

No license file is included. All rights remain with the repository owner.
