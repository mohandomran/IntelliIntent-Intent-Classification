# Results

This folder contains the evaluation results of the project's machine learning models.

- baseline_results.csv: TF-IDF + Logistic Regression baseline metrics.

## Model Comparison

All models were evaluated on the same test set (3,080 samples).

## Model Comparison

All models were evaluated on the same test set (3,080 samples).

| Model | Accuracy | Precision | Recall | F1-score |
|---|---:|---:|---:|---:|
| TF-IDF + Logistic Regression | 85.29% | 86.53% | 85.29% | 85.18% |
| DistilBERT | 91.79% | 92.20% | 91.79% | 91.79% |
| BERT-base | 85.81% | 84.86% | 85.81% | 84.46% |
| RoBERTa-base | 91.59% | 92.00% | 91.59% | 91.54% |
| ALBERT-base-v2 | 81.17% | 82.57% | 81.17% | 80.35% |
| ELECTRA-small | 72.08% | 70.58% | 72.08% | 67.69% |

### Evaluation Notes

- All models use the same held-out test set.
- Precision, Recall, and F1-score use weighted averaging.
- DistilBERT currently achieves the highest test performance.
- RoBERTa-base achieves competitive performance, close to DistilBERT.
- ALBERT-base-v2 has fewer parameters, but achieved lower test performance in this experiment.
- ELECTRA-small was evaluated using an adjusted training configuration of 5 epochs and a learning rate of 5e-5.
- ELECTRA-small achieved lower test performance than the other evaluated transformer models.
- Additional transformer models will be evaluated using the same data split and evaluation procedure.
