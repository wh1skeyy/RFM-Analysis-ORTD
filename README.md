# RFM Analysis (Online Retail)

This project explores customer behavior in an online retail dataset using RFM (Recency, Frequency, Monetary) segmentation. The analysis is implemented in a single Jupyter notebook and produces customer segments (for example, loyal, potential loyal, cost-conscious, high-value, and inactive groups) plus exploratory charts.

## Contents

- `rfm-analysis.ipynb` — data cleaning, exploratory analysis, RFM scoring, segment summaries, and a basket/clustering section (optional heavy dependencies).
- `requirements.txt` — Python dependencies used by the notebook.

## Data

The notebook expects `Online Retail Dataset.xlsx` in the repository root (same folder as `rfm-analysis.ipynb`).

**Source:** [Online Retail Transactions Dataset (Kaggle)](https://www.kaggle.com/datasets/abhishekrp1517/online-retail-transactions-dataset) by Abhishek RP. Kaggle lists the data files as © Original Authors; I found no additional license details in the repository. Obtain and use the dataset in accordance with Kaggle and the dataset’s terms. This repository does not redistribute the raw data.

**Expected file:** `Online Retail Dataset.xlsx` (Excel workbook). If your download has a different name, rename it to match or update the load cell in `rfm-analysis.ipynb`.

## Setup

1. Create and activate a virtual environment (recommended).
2. Install dependencies:

```bash
pip install -r requirements.txt
```

For the basket-analysis portion at the end of the notebook (sentence embeddings and KMeans), install the optional ML packages listed in `requirements.txt` (`scikit-learn`, `sentence-transformers`, `tensorflow`, `tf-keras`). Those steps can take time and download models on first run.

## Running the notebook

Open `rfm-analysis.ipynb` in JupyterLab, Jupyter Notebook, or VS Code and run cells from the top. Notes:

- The notebook was originally developed with Python 3.10; it runs in Python 3.14 with the packages above in practice, but results are best validated against your own run.
- Running “Run All” will execute every cell in order; the final basket-analysis cells perform embedding/model work and are optional.

## Method summary

RFM metrics are derived per customer:

- **RVC (Recency)** — days since the last purchase, grouped into five levels.
- **FVC (Frequency)** — number of unique invoices, grouped into five levels.
- **MVC (Monetary)** — total expenditure, grouped into five levels.
- **RFM** — a combined label formed by concatenating the three level values (for example `153`).

Segmentation rules in the notebook group customers by combinations of these levels (loyal, potential loyal, cost-conscious, high-value, recent, inactive) with supporting tables and charts.

## Key observations (from the original analysis narrative)

The accompanying notebook analysis describes patterns such as a very small set of highly frequent, high-monetary customers, recurring product themes in top lists, and opportunities to convert one-time or inactive buyers. Quantitative details depend on the dataset snapshot and the cleaned subset used in the notebook.

## License

No license file is included in this repository. All rights remain with the repository owner unless a license is added.

---

_Report based on analysis in `rfm-analysis.ipynb`. Dataset: Online Retail Transactions (Kaggle)._ 
