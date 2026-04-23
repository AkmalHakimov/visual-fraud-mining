# Visual Exploration of Fraud Patterns in Credit Card Transactions

This project looks at credit card fraud from an exploratory and visual angle. Instead of jumping straight into building a classifier, the goal here was to actually understand what fraud looks like — how it's distributed, whether it has structure, and how different unsupervised methods pick it up (or don't).

The full write-up is in the `paper/` folder if you want the detailed version.

---

## What this project does

The analysis moves through four stages:

**Exploratory Data Analysis** — understanding the data before touching any models. Class imbalance, transaction amount behavior, time-of-day patterns, and which features actually differ between fraud and non-fraud.

**Dimensionality Reduction** — PCA for a broad global view of the transaction space, t-SNE for a more detailed local picture. Both are used to visualize whether fraud has any visible structure in reduced dimensions.

**Clustering** — K-Means and DBSCAN applied to the PCA representation. The main question here wasn't "can we predict fraud" but "do fraud transactions naturally cluster together, and if so, where."

**Anomaly Detection** — Isolation Forest and Local Outlier Factor (LOF). These treat fraud as unusual behavior rather than a group, which turns out to be a more effective framing for this dataset.

---

## Key findings

Fraud is not randomly scattered across the transaction space. PCA and t-SNE both show partial concentration, though with meaningful overlap with legitimate transactions. That overlap is actually one of the more interesting findings — it explains why the problem is hard.

On the clustering side, K-Means finds regions with higher fraud density but doesn't isolate fraud cleanly. DBSCAN is more informative: the sparse points it labels as noise are nearly 50% fraudulent, even though they're only about 2% of the data.

Isolation Forest outperformed everything else by a significant margin — it flagged roughly 66% of fraud while keeping the false positive rate on legitimate transactions under 2%. LOF, by contrast, was much weaker. Local density alone doesn't explain most fraud behavior in this dataset.

---

## Dataset

The project uses the [Credit Card Fraud Detection dataset from Kaggle](https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud) — 284,807 transactions from European cardholders, 492 of which are fraudulent (0.17%).

The dataset is not included in this repo because it exceeds GitHub's file size limit. Download it from Kaggle and place it at:

```
data/creditcard.csv
```

---

## Repo structure

```
visual-fraud-mining/
├── data/               # Put creditcard.csv here (not tracked)
├── notebooks/          # Jupyter notebooks for each analysis stage
├── results/            # Output figures and plots
├── paper/              # Full written report (.docx)
└── README.md
```

---

## Requirements

The notebooks are written in Python. Main dependencies:

- pandas, numpy
- scikit-learn
- matplotlib, seaborn
- jupyter

---

## Paper

The full paper — *Visual Exploration of Fraud Patterns in Credit Card Transactions* — is in the `paper/` folder. It covers the methodology, results, and discussion in detail, including comparisons across all six methods used (PCA, t-SNE, K-Means, DBSCAN, Isolation Forest, LOF).

Written for the Data Mining course at George Washington University, Spring 2026.
