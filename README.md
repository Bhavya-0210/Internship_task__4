# Internship_task__4
Logistic Regression achieves near-ideal separation on the cleaned Breast Cancer test set (ROC-AUC 0.9960, 71 TN, 39 TP, 1 FP, 3 FN at threshold 0.50), mapping linear scores into probabilities via the sigmoid curve. Lowering the decision threshold (such as 0.30) is worth considering to reduce missed malignant cases while preserving strong precision

A structured repository covering end-to-end data preprocessing, exploratory data analysis, regression modeling, and binary classification workflows implemented and documented in Google Colab.

## Repository Structure

- `Task-4-Logistic-Regression/`: Binary tumor classification (`data.csv`, Breast Cancer Wisconsin Diagnostic) with cleaning, stratified train/test split, feature standardization, confusion matrix, precision/recall/F1, ROC-AUC (`0.9960`), sigmoid visualization, and threshold tuning (`0.30` optimal balance at `0.9825` accuracy).

## Summary of Results

| Task | Problem Type | Dataset | Key Highlights |
| :--- | :--- | :--- | :--- |
| Task 1 | Preprocessing | Titanic | Missing-value handling, encoding, scaling, IQR outlier filtering |
| Task 2 | Exploratory Data Analysis | Titanic | Summary stats, heatmaps, pairplots, distribution insights |
| Task 3 | Multiple Linear Regression | Housing | `R² = 0.5998`, `MAE = 1,071,094.83`, `MSE = 2,022,654,039,310.18` |
| Task 4 | Logistic Regression | Breast Cancer (`data.csv`) | `ROC-AUC = 0.9960`; default `0.50` (`Acc = 0.9649`), tuned `0.30` (`Acc = 0.9825`) |

## Key Visuals & Notes

- **Task 3 (`regression_and_coefficients.png`):** Shows a positive `area`-vs-`price` trend and highlights `bathrooms`, `stories`, and `furnishingstatus_unfurnished` as major drivers.
- **Task 4 (`task4_logistic_regression_plots.png`):** Logistic Regression achieves near-ideal separation on the cleaned Breast Cancer test set (`ROC-AUC 0.9960`, `71 TN`, `39 TP`, `1 FP`, `3 FN` at threshold `0.50`), mapping linear scores into probabilities via the sigmoid curve. Lowering the decision threshold (such as `0.30`) is worth considering to reduce missed malignant cases while preserving strong precision.

## How to Run

1. Open the task notebook (`.ipynb`) in Google Colab or Jupyter.
2. Place the corresponding dataset CSV in the task folder (or update the file path).
3. Run cells sequentially to reproduce metrics, plots, and tables referenced in each task's `README.md`.
