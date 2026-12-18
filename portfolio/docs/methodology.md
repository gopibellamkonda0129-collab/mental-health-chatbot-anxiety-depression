# Methodology

- Data: intents.json (patterns -> tags; responses per tag).
- Model: TF-IDF (1-2 gram) + Logistic Regression.
- Baseline: most-frequent classifier.
- Split: 80/20 (stratified when possible).
- Metrics: Accuracy, Macro F1, Weighted F1.
