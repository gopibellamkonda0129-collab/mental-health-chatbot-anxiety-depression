# Mental Health Chatbot (Intent Classification Baseline)

## Overview
Reproducible NLP baseline built from the project's `intents.json`. It classifies user text into an intent tag and retrieves a dataset response. This is an academic demo only.

> **Safety disclaimer:** This project is NOT a clinical tool, NOT medical advice, and NOT suitable for crisis support. If someone is in immediate danger or considering self-harm, contact local emergency services or a crisis hotline.

## Research question (scoped to available data)
Can we build a reproducible intent-classification baseline from the provided mental-health conversational intents dataset?

## Dataset
- `mental/intents.json` (80 intents; 231 total patterns observed in run)
- Source noted: Kaggle mental-health conversational data / intents JSON

## Method
- TF-IDF (1-2 grams) + Logistic Regression
- Baseline: most-frequent class
- Metrics: Accuracy, Macro F1, Weighted F1 (small-data warning)

## Results (executed run)
| Model | Accuracy | Macro F1 | Weighted F1 |
|---|---:|---:|---:|
| Baseline (most frequent) | 0.0213 | 0.0012 | 0.0009 |
| TF-IDF + Logistic Regression | 0.1277 | 0.0719 | 0.1038 |

Low scores reflect the very small dataset (many intents have 1-3 examples), not a production-ready model.

## How to reproduce
```bash
pip install -r portfolio/requirements.txt
cd portfolio/notebooks
jupyter nbconvert --to notebook --execute chatbot_intent_baseline.ipynb --output chatbot_intent_baseline.executed.ipynb
```

## Limitations
- Tiny dataset; unstable metrics.
- No safety/crisis routing, no clinical validation.
- Retrieval responses are dataset-only.

## Authorship / attribution
- Original project materials were preserved in this folder.
- Author: **Gopi Bellamkonda**. See `CONTRIBUTION_STATEMENT.md`.
