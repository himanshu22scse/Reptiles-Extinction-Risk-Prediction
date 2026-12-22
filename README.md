# Reptiles Extinction Risk Prediction Using Machine Learning Models

Research notebook exploring binary classification of extinction risk among reptile species using conservation status, taxonomy and geographic occurrence features, followed by explainable machine learning.

## Methodology

1. Exclude Data Deficient entries and label Critically Endangered, Endangered and Vulnerable species as threatened.
2. Query GBIF occurrences and derive geographic features, including approximate convex-hull range, occurrence count and country count.
3. Merge conservation and geographic data; climate and human-footprint integration are marked pending in the source.
4. Encode categorical features, scale numerical variables and create a stratified 80/20 train/test split.
5. Compare Logistic Regression, Decision Tree, Random Forest, SVM and XGBoost using classification metrics.
6. Investigate model explanations with SHAP summary, feature-importance and dependence plots.

## Recorded dataset statistics

- Original dataset: 10,368 rows; after removing Data Deficient: 8,866 rows.
- Geographic/model-ready baseline: 2,032 species; train/test: 1,625/407.
- Threatened: 352 (17.3%); non-threatened: 1,680 (82.7%).

## Saved model results

| Model | ROC-AUC | Macro-F1 | Accuracy | Threatened recall |
| --- | ---: | ---: | ---: | ---: |
| Logistic Regression | 0.8690 | 0.6994 | 0.7764 | 0.7746 |
| Decision Tree | 0.7313 | 0.7248 | 0.8354 | 0.5775 |
| Random Forest | 0.9239 | 0.7688 | 0.8870 | 0.4930 |
| SVM | 0.5509 | 0.5076 | 0.7101 | 0.1972 |
| XGBoost | 0.9123 | 0.8002 | 0.8894 | 0.6338 |

Random Forest records the highest ROC-AUC; XGBoost records the highest macro-F1 and accuracy. Logistic Regression records the highest threatened-species recall. Values are read from the original notebook outputs, not independently reproduced.

## Tools

Python · pandas · NumPy · scikit-learn · XGBoost · SHAP · GBIF/pygbif · Shapely · Rasterio · Matplotlib

## Setup

1. Install Python 3.12 or a compatible version for the listed packages.
2. Obtain the original data files and place them according to [data/README.md](data/README.md).
3. From the repository root run:

```bash
python -m venv .venv
# Windows: .venv\Scripts\activate
# macOS/Linux: source .venv/bin/activate
python -m pip install -r requirements.txt
python -m jupyter lab
```

Open `reptiles_extinction_risk_prediction.ipynb`. Run the relevant sections using the expected data. The local copy changes Kaggle input paths to `data/` and converts bare pip install lines to notebook magic commands. Its outputs have been cleared; the exact original and recorded outputs are preserved in `original/`.

## Limitations

Availability of the original datasets and precomputed intermediate files is required. The source includes exploratory or incomplete climate and anthropogenic sections rather than a complete end-to-end pipeline. Preprocessing prior to the train/test split may introduce leakage; validate that category-derived features are excluded and fit transforms only on training data before drawing generalization conclusions. The class imbalance, restricted geographic sample and approximate range calculation also limit interpretation. SHAP explanations do not establish causal drivers. The notebook was not rerun because required datasets are absent.

## Credits

Research: Ashish Pathania, Himanshu Kumar and Purushottam Sharma. Source notebook: [biodiversity-ieee-submission by ashishp001](https://www.kaggle.com/code/ashishp001/biodiversity-ieee-submission). Relevant data sources include conservation-status data and GBIF occurrences. Preserve original attribution and check notebook, data and publication reuse rights before public distribution. No new open-source license is asserted.
