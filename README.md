# IntelliIntent: A Transformer-Based Intent Classification System

## Project Overview

IntelliIntent is an NLP-based intent classification system that identifies the intent behind user messages using traditional machine learning and transformer-based models.

The project uses the **Banking77 dataset**, which contains customer service queries across 77 banking-related intent categories.

Our goal is to compare traditional machine learning with modern transformer architectures and identify the most effective model for intent classification.

## Dataset

- **Dataset:** Banking77
- **Source:** [Hugging Face – PolyAI/Banking77](https://huggingface.co/datasets/PolyAI/banking77)
- **Total samples:** 13,083
- **Training samples:** 10,003
- **Test samples:** 3,080
- **Number of intent classes:** 77

## Models

We evaluate a baseline model and six transformer architectures:

1. TF-IDF + Logistic Regression (Baseline)
2. DistilBERT
3. BERT-base
4. RoBERTa-base
5. ALBERT-base-v2
6. ELECTRA-small
7. DeBERTa-v3-small

## Repository Structure

```text
IntelliIntent-Intent-Classification/
│
├── data/
├── notebooks/
├── models/
├── results/
├── docs/
├── api/
├── frontend/
└── README.md
```

## Model Comparison

All models were evaluated on the same held-out test set of 3,080 samples.

| Model | Accuracy | Precision | Recall | F1-score |
|---|---:|---:|---:|---:|
| TF-IDF + Logistic Regression | 85.29% | 86.53% | 85.29% | 85.18% |
| DistilBERT | 91.79% | 92.20% | 91.79% | 91.79% |
| BERT-base | 85.81% | 84.86% | 85.81% | 84.46% |
| RoBERTa-base | 91.59% | 92.00% | 91.59% | 91.54% |
| ALBERT-base-v2 | 81.17% | 82.57% | 81.17% | 80.35% |
| ELECTRA-small | 72.08% | 70.58% | 72.08% | 67.69% |
| DeBERTa-v3-small | 72.37% | 73.06% | 72.37% | 70.00% |

**Best-performing model:** DistilBERT, with 91.79% test accuracy.

### Accuracy Comparison

![Test Accuracy Comparison](results/accuracy_comparison.png)

For detailed results, see the [`results/`](results/) folder.

## Repository Contents

- `data/`: Dataset information and data preparation documentation.
- `notebooks/`: Shared data notebook and individual model training notebooks.
- `models/`: Model checkpoint information and download links.
- [`results/`](results/README.md): Detailed evaluation results, model comparison table, and accuracy visualization.
- `docs/`: Project documentation.
- `api/`: API documentation and planned deployment.
- `frontend/`: Frontend documentation.

## Technologies Used

- Python
- PyTorch
- Hugging Face Transformers
- Hugging Face Datasets
- Scikit-learn
- Pandas and NumPy
- Matplotlib and Seaborn
- Google Colab

## Evaluation Metrics

The models are evaluated using:

- Accuracy
- Weighted Precision
- Weighted Recall
- Weighted F1-score
- Confusion Matrix

## How to Run

1. Clone this repository.
2. Open the notebooks using Google Colab or Jupyter Notebook.
3. Install the required dependencies.
4. Run the shared data and baseline notebook.
5. Run each model notebook to reproduce its training and evaluation.

## Team Contributions

The project was developed collaboratively by the following five team members:

| Team Member | Student ID | Contribution |
|---|---|---|
| مؤمن أيمن محمد | 931240381 | DistilBERT implementation, fine-tuning, evaluation, project documentation, and README organization |
| يوسف عمرو سيد حسين | 931260029 | BERT implementation, fine-tuning, and evaluation |
| مصطفى محمد عبدالحميد | 931240361 | TF-IDF + Logistic Regression baseline implementation and ALBERT fine-tuning |
| مهند وائل عبدالحميد | 931260157 | RoBERTa implementation, fine-tuning, and evaluation |
| يوسف أحمد عبدالفتاح | 931260067 | ELECTRA and DeBERTa implementation, fine-tuning, and evaluation |

All team members contributed to result analysis, project discussions, and final project integration.
## Project Goal

The main objective is to investigate how different machine learning and transformer architectures perform on banking intent classification and compare their effectiveness using consistent evaluation metrics.
