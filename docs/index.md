---
title: RFM Analysis (Online Retail)
description: Customer segmentation of an online retail transactions dataset using Recency, Frequency, and Monetary scoring in a Jupyter notebook.
group: data-ml
status: active
stack:
  - Python
  - pandas
  - NumPy
  - Matplotlib
  - Seaborn
  - scikit-learn
repo: https://github.com/wh1skeyy/RFM-Analysis-ORTD
---

# RFM Analysis (Online Retail)

This repository contains a Jupyter notebook that cleans an online retail transactions dataset, explores sales patterns, and segments customers with RFM (Recency, Frequency, Monetary) scoring.

## What the notebook covers

- **Data cleaning** — removes missing descriptions, duplicate rows, zero-price rows, and bad-debt invoice markers; handles missing customer IDs for analysis.
- **Exploratory analysis** — sales by country, returns, repeat purchases, popular products, revenue drivers, and monthly invoice volume.
- **RFM scoring** — computes per-customer recency, frequency, and monetary values, bins them into five levels, and combines them into an RFM label.
- **Segments** — summarizes loyal, potential loyal, cost-conscious, high-value, recent, and inactive customer groups.
- **Basket analysis (optional)** — clusters product descriptions with sentence embeddings and KMeans; requires optional ML dependencies and can download a model on first run.

## Quick links

- [Getting started](./getting-started.md)
- [Architecture](./architecture.md)
- [Usage](./usage.md)
- [Troubleshooting](./troubleshooting.md)
