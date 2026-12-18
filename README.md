# Mental Health Chatbot Intent Baseline (Academic Demo)

Safety-disclaimed NLP intent-classification baseline for a mental-health chatbot dataset (TF-IDF + Logistic Regression).

## Problem
Build a safe, reproducible intent-classification baseline for a mental-health support chatbot dataset (anxiety/depression-oriented intents).

## Approach
Loaded intents JSON, performed basic EDA, trained a TF-IDF + Logistic Regression intent classifier with a most-frequent baseline, and evaluated accuracy/F1; includes an explicit safety disclaimer (not clinical/crisis support).

## Results (from executed run)
| Model | Accuracy | Macro_F1 | Weighted_F1 |
| --- | --- | --- | --- |
| Baseline (most frequent) | 0.0213 | 0.0012 | 0.0009 |
| TFIDF + Logistic Regression | 0.1277 | 0.0719 | 0.1038 |

> Metrics are from the executed notebook run saved in `portfolio/reports/model_metrics.csv`. See the executed notebook for full outputs.

## Repository structure
- `portfolio/` — reproducible project package
  - `notebooks/chatbot_intent_baseline.ipynb` — source notebook
  - `notebooks/chatbot_intent_baseline.executed.ipynb` — executed notebook with outputs
  - `reports/` — metrics, summaries, and figures
  - `docs/` — methodology, results, limitations, references, data dictionary
  - `README.md` — detailed portfolio documentation
  - `CONTRIBUTION_STATEMENT.md` — authorship statement
- `README.md` — this file
- `LICENSE` — MIT license

## How to run
```bash
pip install -r portfolio/requirements.txt
cd portfolio/notebooks
jupyter nbconvert --to notebook --execute chatbot_intent_baseline.ipynb --output chatbot_intent_baseline.executed.ipynb
```

## Data
Local `mental/mentalhealth (1).json` intents dataset included in project materials. No synthetic data added.

## Notes / limitations
- This is an academic/portfolio project; see `portfolio/docs/limitations.md` for full limitations.
- Original local working materials were kept locally but are excluded from GitHub to keep the repo clean.

## Author
**Gopi Bellamkonda**
