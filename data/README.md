# Data

**Dataset:** Wine Quality (red and white Vinho Verde wine)
**Source:** UCI Machine Learning Repository
**Link:** https://archive.ics.uci.edu/dataset/186/wine+quality
**Original authors:** P. Cortez, A. Cerdeira, F. Almeida, T. Matos, J. Reis (2009)
**License:** CC BY 4.0

## Files
`data/raw/winequality-red.csv` and `data/raw/winequality-white.csv` are copies of the UCI files (small, so they are committed to keep the notebook reproducible). In these copies the header row is missing, so the notebook adds the column names from the UCI documentation.

## Contents
- 1,599 red and 4,898 white samples
- 11 physicochemical input features (fixed acidity, volatile acidity, citric acid, residual sugar, chlorides, free sulfur dioxide, total sulfur dioxide, density, pH, sulphates, alcohol)
- 1 sensory target: `quality` (median expert score, 0-10)
- No missing values, but 1,177 exact duplicate rows across both files
