# DM-03 – Development history

Repository: https://github.com/seymakrkrt3334/online-shopping-purchase-prediction

## Submission 1 – December 6, 2026

The initial phase established the exploratory analysis, data preprocessing, baseline classification models and model evaluation (notebooks 01–06). Decision Tree achieved mean CV F1 0.2985 and holdout F1 0.3126. The original submitted files should be included separately without modification; they are not identified as an original submission archive in the current snapshot.

## Final development phase

| Date | Work documented in the development conversation and saved project |
| --- | --- |
| December 11 | Class-weight comparison and hyperparameter searches (07–08) |
| December 12 | Missing-attribute robustness experiments (09) |
| December 13 | Permutation importance and feature removal (10) |
| December 14 | Prediction reliability and threshold diagnostics (11) |
| December 15 | Final comparisons (12); additional prediction records, runtime logs, partition information, reproduction checks and discussion updates across notebooks |

Dates above describe the observed workflow, not a reconstructed Git commit log. Use the actual GITHUB_HISTORY.txt export as the authoritative version history.

## Improvements

- Added class weighting and parameter searches for Decision Tree, Random Forest and Logistic Regression; original weaker results retained.
- Added controlled random missing-attribute experiments, importance analysis, masking and retrained feature removal.
- Added probability diagnostics and development-selected thresholds.
- Added fold-level predictions, actual labels, configuration files, runtime records and partition membership tables.
- Repeated baseline and optimization experiments; recorded reproduction comparisons without replacing the original optimized model files.

## Problems and solutions

- Notebook 09 indentation error: corrected the affected code cell and reran the experiment.
- Notebook 07 kernel crash: limited parallel execution and reran the experiments; the exact crash cause was not established.
- Notebook 08 variable ordering: defined parameter grids before searches.
- Notebook 12 model-file loading error: revised the comparison notebook to use the existing model files and reran it.
- Notebook 10 undefined variables: reran notebook cells in order to initialize the kernel state.
- Notebook 09 incorrect runtime measurement: moved the timer around the actual experiment loop instead of the final display/check cell.
- VS Code save conflicts: backed up the disk version before replacing it with the intended saved notebook, then checked Git status.

## Final checks still required

Confirm the final Markdown edits in notebooks 10 and 11, export the real Git log, include the actual Submission 1 files, verify a clean environment run and assemble the final report and ZIP. Do not recreate or invent historical versions.

Generate the Git history from the repository root:

```bash
git --no-pager log --all --date=iso --stat > GITHUB_HISTORY.txt
```
