# Global University Rankings & Geospatial Analysis (CWUR 2018–2019)

A reproducible exploratory, geospatial, network-similarity, inferential, and
score-decomposition analysis of the Center for World University Rankings
(CWUR) 2018–19 top 1,000 institutions across 61 countries/territories.

Kaggle notebook: https://www.kaggle.com/code/hamidabedinlou/global-university-rankings-2018-2019

## Highlights

- Censoring-aware handling of `-` / `>1000` rank entries instead of silently
  dropping or imputing them.
- Composite score distribution: mean 75.03, median 73.75, range 69.8–100.0;
  42 institutions above 85 and 11 above 90.
- Country concentration: USA (213), China (108), United Kingdom (62),
  France (58), and Japan (56) together hold 49.7% of ranked institutions;
  19 countries hold at least one Top-100 institution.
- Country profile similarity network: 26 country hubs, 35 geodesic arcs
  (16 cross-continental).
- Nonparametric inference: Kruskal–Wallis H = 87.89, p = 4.31e-15, with
  Holm-corrected pairwise comparisons (14/45 significant).
- Composite-score reconstruction with 5-fold CV: HistGradientBoosting
  R² = 0.9855, RMSE = 0.56 points. This is a decomposition of how the
  published score is built from its components, not an independent
  prediction of university quality — the circularity is stated explicitly
  in the notebook.

## Data

CWUR World University Rankings 2018–19, via the Kaggle mirror
`eighteen_nineteen_university_datasets`. See the notebook's provenance
section for the official CWUR methodology reference. The notebook runs
end-to-end on Kaggle with the dataset attached.

## Contents

- `global-university-rankings-cwur.ipynb` — full analysis notebook
- `requirements.txt` — Python dependencies

## Author

Hamid Abedinlou — MSc Medical Biotechnology, ML/DL for biomedical and
analytical data. Kaggle: https://www.kaggle.com/hamidabedinlou
