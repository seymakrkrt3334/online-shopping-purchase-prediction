# Results and Discussion – DM-03

## Baseline comparison

Decision Tree was selected using mean five-fold cross-validation F1-score (0.2985). Its CV F1 standard deviation was 0.0301. The Dummy Classifier achieved CV accuracy of 0.8452 and F1 of 0.0000. Accuracy alone is not sufficient for assessing minority-class performance.

## Independent test evaluation

The test set contained 2466 sessions, including 381 purchasing sessions (15.45%). The selected baseline achieved test accuracy of 0.7806, precision of 0.3030, recall of 0.3228, F1-score of 0.3126, ROC-AUC of 0.5936, and average precision of 0.2024.

## Model-specific observations

- **Decision Tree**: CV F1 0.2985, test F1 0.3126, test purchase recall 32.28%, and CV accuracy difference from the dummy reference -6.59 percentage points.
- **KNN**: CV F1 0.2089, test F1 0.1794, test purchase recall 12.34%, and CV accuracy difference from the dummy reference -1.69 percentage points.
- **Random Forest**: CV F1 0.1290, test F1 0.1451, test purchase recall 8.40%, and CV accuracy difference from the dummy reference +0.19 percentage points.
- **Logistic Regression**: CV F1 0.0397, test F1 0.0354, test purchase recall 1.84%, and CV accuracy difference from the dummy reference -0.14 percentage points.
- **Dummy Classifier**: CV F1 0.0000, test F1 0.0000, test purchase recall 0.00%, and CV accuracy difference from the dummy reference +0.00 percentage points.

## Error analysis and generalization

The selected baseline missed 258 purchasing sessions (67.72%) and generated 283 false purchase predictions. Its CV minus test F1 difference was -1.40 percentage points. This descriptive difference alone does not establish overfitting or statistical significance.

The CV ROC-AUC leader(s) were Random Forest; the average precision leader(s) were Random Forest. Ranking metrics and fixed-threshold F1 measure different aspects of performance.

## Computational cost

The shortest recorded total runtime was 7.17 seconds (Dummy Classifier). Runtime includes cross-validation and the final training fit, and depends on hardware and parallelism.

## Limitations and future work

The results are initial baseline experiments on an imbalanced dataset. PageValues was excluded as a precaution against possible leakage; its exclusion does not prove that leakage exists. The timing and availability of features at prediction time require further verification. The observed class-performance differences do not establish a causal effect of imbalance. Five-fold standard deviations are descriptive, not confidence intervals. No hyperparameter tuning, missing-attribute robustness or probability calibration claims are made here. Future model selection and tuning should use training-only validation; previously inspected test results must not guide parameter choices. A fresh evaluation set or a prespecified nested validation protocol should be considered for final comparisons.

## Conclusion

The selected baseline was Decision Tree based on CV F1-score. The findings establish a reference for later controlled experiments, including class imbalance handling, missing attributes, feature importance and prediction reliability.
