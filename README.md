# Driving Exams in Estonia — Group D11
**Course:** LTAT.02.002 Introduction to Data Science (Autumn 2026), University of Tartu  
**Authors:** Aivar Allik, Martti Segasaar

## Goal & Overview
Using Transpordiamet practical driving exam records (`2021–2026`), we analyze regional, seasonal, candidate-history, and examiner pass-rate patterns and predict pass likelihood (`SOORITATUD` vs. `MITTE_SOORITATUD`) strictly from pre-exam features without post-exam leakage (`KESTUS`, `KATK_POHJUS`, `MITTEARVESTATUD`, `VEAD`).

## Files
- `se_2021.csv` – `se_2026.csv`: Raw yearly exam CSVs (`263,066` rows total)
- `IDS2026_HW07.ipynb`: Business & Data Understanding + Exploratory Data Analysis
- `IDS2026_HW10.ipynb`: Combines `se_2021.csv`–`se_2026.csv`, exports `se_train_2021_2024.csv` and `se_test_2025_2026.csv`, runs chronological modeling/evaluation, and generates poster figures

## Results (2025–2026 Chronological Test, n = 77,737)
- `HistGradientBoostingClassifier` (with `EKSAMINEERIJA`): ROC AUC `0.7166`, Log Loss `0.6094`, Accuracy `65.86%`
- `Empirical Baseline` (`BYROO_GROUP × attempt`): ROC AUC `0.5966`, Log Loss `0.6715`, Accuracy `58.75%`

## How to Reproduce
Place `se_2021.csv`–`se_2026.csv` in the repository root, open `IDS2026_HW10.ipynb`, and run **`Kernel > Restart & Run All`**.
