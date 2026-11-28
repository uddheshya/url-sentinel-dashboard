# URL Sentinel — Malicious URL Detection

**Live dashboard:** [uddheshya.github.io/url-sentinel-dashboard](https://uddheshya.github.io/url-sentinel-dashboard/)

URL Sentinel is an interactive, browser-based dashboard for exploring saved results from a malicious URL detection project. It brings dataset profiles, domain-disjoint evaluation, model metrics, risk calibration, feature ablation, and cross-dataset transfer diagnostics into one place.

## Dashboard contents

- Logistic Regression, Random Forest, and XGBoost results
- Five split runs (seeds 42–46) on one fixed sampled source corpus
- Domain-disjoint train, calibration, and test partitions
- Source results and a separate URL-Phish v2 transfer evaluation
- Calibration, risk, and feature-ablation summaries
- Interactive charts, metric and seed selectors, and CSV downloads

## Important scope

This is a static dashboard of saved evaluation outputs. It does not scan live websites or run predictions on newly entered URLs. The five seeds reuse the same sampled corpus, so their variation describes split sensitivity rather than five independent datasets. External-set results are transfer diagnostics; source calibration and risk guarantees should not be assumed to transfer under dataset shift.

## Data and methods

The dashboard describes a PhiUSIIL source sample and URL-Phish v2 transfer sample, using URL-string features and domain-level separation. Refer to the project files and dataset records for complete provenance and reproducibility details.

## Hosting

GitHub Pages serves the site from the `main` branch at the repository root. The site is available at the live dashboard link above on laptops with internet access. Future updates can be published by committing an updated `index.html`. Availability depends on the GitHub account, repository, and Pages service remaining active.
