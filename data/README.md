# Data

**Dataset:** Wine Quality (red and white Vinho Verde wine)
**Source:** UCI Machine Learning Repository
**Link:** https://archive.ics.uci.edu/dataset/186/wine+quality
**Original authors:** P. Cortez, A. Cerdeira, F. Almeida, T. Matos, J. Reis (2009)

## How to get the data
Download `winequality-red.csv` and `winequality-white.csv` from the link above and place them in `data/raw/`.
The CSV files are ignored by git (see `.gitignore`) so the repository stays small.

## Contents
- 1,599 red and 4,898 white samples
- 11 physicochemical input features (fixed acidity, volatile acidity, citric acid, residual sugar, chlorides, free sulfur dioxide, total sulfur dioxide, density, pH, sulphates, alcohol)
- 1 sensory target: `quality` (median expert score, 0-10)
- No missing values
