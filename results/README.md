# Results

This folder contains the evaluation results of the project's machine learning models.

- baseline_results.csv: TF-IDF + Logistic Regression baseline metrics.

## Model Comparison

All metrics below are evaluated on the same test set (3,080 samples).

| Model | Accuracy | Precision | Recall | F1-score |
|---|---:|---:|---:|---:|
| TF-IDF + Logistic Regression | 85.29% | 86.53% | 85.29% | 85.18% |
| DistilBERT | 91.79% | 92.20% | 91.79% | 91.79% |

### Evaluation Notes

- Both models were evaluated on the same held-out test set.
- Precision, Recall, and F1-score use weighted averaging.
- DistilBERT currently achieves the best test performance.
- More transformer models will be evaluated using the same data split and evaluation procedure.
