# Experiments and Results

## Data
231 pattern examples across 79 intent tags (small, sparse).

## Results (executed)
| Model | Accuracy | Macro F1 | Weighted F1 |
|---|---:|---:|---:|
| Baseline (most frequent) | 0.0213 | 0.0012 | 0.0009 |
| TF-IDF + Logistic Regression | 0.1277 | 0.0719 | 0.1038 |

Performance is limited by tiny per-intent sample sizes.
