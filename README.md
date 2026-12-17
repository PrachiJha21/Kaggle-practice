# Titanic Survival Prediction (Practice)

> ⚠️ **Archived practice work.** This notebook was created about 2 years ago as a learning exercise and is being documented/uploaded purely to clear local disk space. It is not actively maintained.

## Overview

A minimal "getting started" notebook for the Kaggle [Titanic: Machine Learning from Disaster](https://www.kaggle.com/competitions/titanic) competition.

## What it does

1. Loads `train.csv` and `test.csv` from `/kaggle/input/titanic/`
2. Computes survival rates by sex:
   - Women: ~74.2%
   - Men: ~18.9%
3. Trains a `RandomForestClassifier` (`n_estimators=100`, `max_depth=5`, `random_state=1`)
4. Uses features: `Pclass`, `Sex`, `SibSp`, `Parch` (one-hot encoded via `pd.get_dummies`)
5. Writes predictions to `submission.csv`

## Requirements

- Python 3.10+
- `numpy`, `pandas`, `scikit-learn`

## Usage

Run the notebook in a Kaggle environment (or locally after downloading the Titanic data to `/kaggle/input/titanic/`). The final cell produces `submission.csv`.

## Status

- **Archived / for reference only**
- No further updates planned
- Kept to document early ML practice work
