# Mental Health Chatbot Intent Baseline

**Gopi Bellamkonda** · Academic data science portfolio project

Safety-disclaimed NLP baseline that classifies user intents for a mental-health support chatbot dataset.

## Overview

This academic demo loads an intents dataset, performs basic exploration, and compares a most-frequent baseline with a TF-IDF plus Logistic Regression classifier. The project explicitly states that it is not clinical or crisis support.

## Approach

- Loaded and explored the local intents data.
- Built a TF-IDF plus Logistic Regression intent classifier.
- Compared against a most-frequent baseline using accuracy, macro F1, and weighted F1.
- Included an explicit safety disclaimer and limitations section.

## Key results

| Model | Accuracy | Macro F1 | Weighted F1 |
|---|---|---|---|
| TF-IDF + Logistic Regression | 0.1277 | 0.0719 | 0.1038 |
| Baseline (most frequent) | 0.0213 | 0.0012 | 0.0009 |

Metrics are reproduced from `portfolio/reports/model_metrics.csv`; full outputs are in the executed notebook.

## Repository layout

- `README.md` — project overview and reproduction steps
- `.gitignore` — excludes local raw data, notes, and generated files
- `portfolio/` — complete reproducible project package
  - `notebooks/` — source and executed notebooks
  - `docs/` — methodology, results, limitations, and references
  - `reports/` — metrics, figures, and run summary
  - `requirements.txt` — pinned analysis dependencies

## Reproduce

```bash
pip install -r portfolio/requirements.txt
cd portfolio/notebooks
jupyter nbconvert --to notebook --execute chatbot_intent_baseline.ipynb --output chatbot_intent_baseline.executed.ipynb
```

## Data

Local intents JSON retained outside Git to keep the repository root clean. No synthetic data were added.

## Notes

This is an academic baseline, not a clinical tool or crisis-support system; performance is limited by the small intent dataset. Original local working materials are preserved outside Git; the committed tree is intentionally limited to documentation and reproducible code.

## Author

**Gopi Bellamkonda**
