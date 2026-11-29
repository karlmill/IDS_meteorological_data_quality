# Meteorological Data Quality Assessment (D12)

Project for the course Introduction to Data Science (LTAT.02.002).

Team members:
- Rasmus Raie
- Artur Ilumäe
- Karl Miller

## Motivation and goal
Estonia's public meteorological data is in a messy format that is hard to use.
Our goal is to clean it into a usable table and build a model that predicts the
next day's mean air temperature for each station. Measurements that differ a lot
from the prediction can be flagged as possible errors.

## Files
- `IDS2026_HW10.ipynb` – data cleaning, model, evaluation and graphs
- `f_kliima_paev20261108204219.csv` – original data (25 stations, Jan 2025 – Nov 2026)
- `cleaned_data.csv` – cleaned data: one row per station per day

## How to repeat the analysis
1. Install Python 3 and the packages: `pip install pandas numpy scikit-learn matplotlib`
2. Put the original CSV in the same folder as the notebook.
3. Run all notebook cells from top to bottom.

## Limitations
Not all stations measure every attribute (e.g. radiation, sunshine), so some
columns contain missing values. The model currently predicts only mean temperature.
