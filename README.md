# Recommender Systems Survey (2023–2026)

A research survey and experimental reproduction project exploring recent advancements in Machine Learning-based Recommender Systems.

## Overview

This project reviews recent research in Recommender Systems published between 2023 and 2026. It explores different recommendation approaches, compares existing methods, investigates research challenges, and reproduces selected published studies.

The project includes a collection of 25 research papers, literature analysis, experimental implementations, evaluation results, and training logs.

## Project Objectives

- Review 25–30 peer-reviewed research papers published between 2023 and 2026.
- Identify major research directions and categorize recommendation techniques.
- Compare different models, datasets, and evaluation metrics.
- Identify research gaps and future research opportunities.
- Reproduce the experimental results of at least two selected research papers.

## Research Papers Selected for Reproduction

### Paper 01: SVD-AE

**Title:** SVD-AE: Simple Autoencoders for Collaborative Filtering  
**Venue:** IJCAI 2024

**Overview:**
This paper introduces SVD-AE, a lightweight collaborative filtering approach that uses truncated Singular Value Decomposition (SVD) to improve recommendation performance, computational efficiency, and robustness to noisy interactions.

**Our Reproduction:**
- Dataset: MovieLens 1M
- Model: SVD-AE
- Evaluation: HR@K, NDCG@K, Recall@K, Precision@K, PSP@K, and AUC
- Implementation: Python

### Paper 02: Algorithm Comparison

**Title:** Comparison of Selected Algorithms in Movie Recommender System  
**Authors:** Bogdan Walek and Ondřej Sládek  
**Venue:** Applied Sciences, 2025  
**DOI:** [10.3390/app15179518](https://doi.org/10.3390/app15179518)

**Overview:**
This study compares multiple collaborative filtering algorithms for movie recommendation and evaluates their recommendation performance.

**Algorithms:**
- SVD
- CoClustering
- NMF
- SlopeOne
- KNNBaseline
- BaselineOnly

**Our Reproduction:**
- Dataset: MovieLens 100K
- Library: Scikit-Surprise
- Evaluation: Rating prediction and recommendation metrics

## Repository Structure

```text
Recommender-Systems-Survey-03-16/
│
├── Recommender-Systems-Survey/
│   │
│   ├── papers/
│   │   ├── annotated_papers/
│   │   └── paper_list.xlsx
│   │
│   ├── reproduction/
│   │   ├── paper_01/
│   │   │   ├── code/
│   │   │   ├── results/
│   │   │   └── training_logs/
│   │   │
│   │   └── paper_02/
│   │       ├── code/
│   │       ├── results/
│   │       └── training_logs/
│   │
│   ├── analysis/
│   │   ├── taxonomy/
│   │   ├── comparative_analysis/
│   │   ├── datasets_metrics/
│   │   └── research_gaps/
│   │
│   ├── presentation/
│   │
│   └── README.md
│
└── .gitmodules
```

*The directory structure represents the planned organization of the project.*

## Datasets

The project uses publicly available recommendation datasets, including:

- MovieLens 100K
- MovieLens 1M

Dataset sources:

- [MovieLens 100K – GroupLens](https://grouplens.org/datasets/movielens/100k/)
- [MovieLens 1M – GroupLens](https://grouplens.org/datasets/movielens/1m/)

## Evaluation Metrics

The experiments use recommendation evaluation metrics, including:

| Metric | Description |
|---|---|
| HR@K | Hit Rate at Top-K |
| NDCG@K | Normalized Discounted Cumulative Gain |
| Precision@K | Precision at Top-K |
| Recall@K | Recall at Top-K |
| RMSE | Root Mean Squared Error |
| MAE | Mean Absolute Error |
| AUC | Area Under the ROC Curve |

## Technologies Used

- Python
- NumPy
- Pandas
- Scikit-Learn
- PyTorch
- Scikit-Surprise
- Matplotlib
- Seaborn
- Jupyter Notebook
- Git and GitHub

## Experimental Reproduction

For each selected paper, the project aims to:

1. Study the original research methodology.
2. Prepare the required dataset.
3. Implement or run the proposed method.
4. Evaluate the model using the selected metrics.
5. Compare reproduced results with the reported results.
6. Document experimental configurations, results, and training logs.

Differences between original and reproduced results will be analysed and documented.

## Research Analysis

The survey also focuses on:

- Taxonomy of recommendation approaches.
- Comparative analysis of recent research.
- Common datasets and evaluation methodologies.
- Limitations of existing approaches.
- Research gaps and future directions.

## Contributors

- **Humaira Mumtahin Mahi**
- **[Sumaiya Rahman]**

## Project Status

Ongoing — Research paper collection, literature analysis, and experimental reproduction.

## A movie Recomendation system 
- https://movie-recommendation-system-6xkck4mgywmzmsk3kbaa9t.streamlit.app/

---

**Academic Project:** Machine Learning Survey  
**Research Domain:** Recommender Systems  
**Publication Period:** 2023–2026
