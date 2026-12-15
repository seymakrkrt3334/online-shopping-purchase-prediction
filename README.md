# DM-03 – Online Shopping Purchase Prediction

**Course:** CENG424 – Data Mining  
**Final submission:** December 17, 2026  
**Repository:** https://github.com/seymakrkrt3334/online-shopping-purchase-prediction

## 1. Project overview

This project investigates whether an online shopping session ends in a purchase. It compares baseline and optimized classification models, examines class imbalance and missing attributes, evaluates feature importance, and analyzes the reliability of predicted probabilities.

## 2. Dataset and methodology

The UCI Online Shoppers Purchasing Intention dataset (ID 468) contains 12,330 sessions, 17 input attributes and the binary target Revenue. All records are retained, including 125 duplicate records. PageValues is excluded as a precaution because its availability at prediction time is uncertain; 16 input attributes remain. Numerical variables are median-imputed and standardized; categorical variables are most-frequent-imputed and one-hot encoded. Preprocessing is fitted within each training fold.

The original train/test partition contains 9,864 and 2,466 sessions, respectively. Identical input rows are grouped using their pandas hashes, and StratifiedGroupKFold (five folds, shuffle enabled, seed 42) is used for the split and development validation. Grouping is by identical inputs, not verified customer identifiers. See DATASET_SOURCE.md for the source and exact file fingerprint.

## 3. Environment setup

The recorded notebook kernel uses Python 3.11.18. The supplied requirements.txt lists direct dependencies with versions from the original environment inventory; requirements_original.txt preserves that inventory. Fresh installation has not yet been verified. The recorded scikit-learn version is 1.9.1. Use the matching environment for serialized joblib artifacts; load only trusted project files.

From the repository root, in Windows Git Bash:

```bash
python --version
python -m venv .venv
source .venv/Scripts/activate
python -m pip install -r requirements.txt
python -m pip check
python -m ipykernel install --user --name dm03-repro --display-name "Python (DM03 reproduction)"
```

On Linux/macOS use `source .venv/bin/activate` instead. Alternatively, select the existing working dm03 kernel in VS Code. If installation fails, record the error and verify actual package versions in that working kernel before changing pins. Do not silently substitute versions or reuse incompatible model binaries.

## 4. Execution instructions

Keep the original repository layout below. Run the notebooks in numerical order, using a fresh kernel for each notebook. In VS Code, open the repository folder, select the appropriate kernel, and use Restart followed by Run All. Save the notebook after checking its output. The notebooks resolve paths relative to the repository root or its notebooks/ directory.

| Notebook | Purpose |
| --- | --- |
| 01_dataset_exploration.ipynb | Dataset inspection, class distribution and exploratory figures |
| 02_data_preprocessing.ipynb | Data partitioning, preprocessing and fold assignment files |
| 03_baseline_models.ipynb | Five baseline classifiers, CV predictions and fitted models |
| 04_model_evaluation.ipynb | Baseline holdout metrics, confusion matrices and curves |
| 05_experimental_analysis.ipynb | Baseline comparisons, stability and error analysis |
| 06_results_interpretation.ipynb | Baseline discussion and final discussion notes |
| 07_class_imbalance.ipynb | Unweighted versus balanced classifiers |
| 08_hyperparameter_optimization.ipynb | Grid/randomized searches and selected-model validation |
| 09_missing_attributes.ipynb | Randomly masked validation inputs at 0%, 10%, 30%, 50% |
| 10_feature_importance.ipynb | Permutation importance, feature masking and retrained removal |
| 11_prediction_reliability.ipynb | Probability quality, calibration diagnostics and thresholds |
| 12_final_model_comparison.ipynb | Baseline, optimized and threshold-adjusted holdout comparison |

For a clean reproduction, work in a separate copy of the project, keep the raw CSV and source notebooks, and regenerate processed data and models in order. Notebook 08 preserves existing optimized model files; remove those files only in the separate reproduction copy if testing regeneration. Keep original result files backed up before running any notebook that writes CSVs or figures. The notebook 06 final discussion is a retrospective Markdown section; its generated draft file concerns the baseline phase.

## 5. Repository layout

```text
online-shopping-purchase-prediction/
  data/raw/online_shoppers_intention.csv
  data/processed/prepared_data.joblib
  data/processed/preprocessor.joblib
  models/                      # five baseline and three optimized pipelines
  notebooks/                  # 01–12
  results/tables/              # metrics, splits, search candidates, curve points
  results/predictions/         # actual labels and predicted labels/probabilities
  results/figures/             # experimental plots
  results/configurations/      # seeds and experiment settings
  results/execution_logs/      # recorded runtime measurements
  reports/results_and_discussion_draft.md
  README.md
  requirements.txt
```

For the course submission, retain an executable copy of this layout under 02_Code/ (including its required input/output directories), or reconstruct the layout from 03_Datasets/, 04_Results/ and 05_Figures/ before execution. Do not move notebooks and datasets into unrelated sibling folders and expect the existing relative paths to work unchanged.

## 6. Results and verification

Decision Tree was the strongest baseline by mean development F1 (0.2985). Optimized Random Forest was selected by mean development F1 (0.4116), and achieved holdout F1 0.4223, recall 0.7743 and ROC-AUC 0.7868. The complete results, including weaker configurations, are retained in the CSV files. See `results/tables/final_model_results.csv` for all eleven final model variants.

Expected checks: 12,330 partition records, 9,864 validation assignments, 49,320 baseline CV predictions, 59,184 class-weight predictions, 29,592 optimization predictions, 118,368 missing-attribute predictions, 118,368 retrained-removal predictions, 118,368 masking predictions, 29,592 reliability predictions and 27,126 final test predictions. These are experiment records, not distinct people. Runtime varies by hardware and parallelism.

## 7. Limitations and status

The holdout was inspected during baseline development, so the final comparison is not a new independent confirmation. Development folds were reused for parameter selection and diagnostics; feature rankings and candidate thresholds are exploratory. Random masking is a simulated missingness mechanism, and probability recalibration was not performed. Accuracy alone is misleading under class imbalance.

The uploaded project snapshot contains the main experiments and recorded outputs. Final interpretation edits, a fresh-environment execution test, the technical report, and the original Submission 1 archive must be checked before submission. No clean-environment run is claimed in this README.
