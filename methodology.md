# Methodology

## 1. Refined research question
Using only physicochemical measurements, how well can a model classify a Portuguese Vinho Verde wine (red or white) as **good** (median expert score >= 7) versus **not good** (score <= 6), and which kind of model, a distance-based KNN or a tree-based Random Forest, does this better?

## 2. Dataset description
- **Source:** UCI Machine Learning Repository, *Wine Quality* (Cortez et al., 2009), https://archive.ics.uci.edu/dataset/186/wine+quality, licensed CC BY 4.0. The CSV files used in this repo are a copy of the UCI red and white files (a public GitHub mirror with no header row; column names added from the UCI documentation).
- **Size:** 1,599 red + 4,898 white = 6,497 rows.
- **Features (11 numeric):** fixed acidity, volatile acidity, citric acid, residual sugar, chlorides, free sulfur dioxide, total sulfur dioxide, density, pH, sulphates, alcohol. I add the wine type (red/white).
- **Target:** `quality`, the median score (0-10) from at least three experts, converted to `good = 1` if quality >= 7.
- **Limitations:**
  - Classes are imbalanced (about 19% good after cleaning).
  - 1,177 exact duplicate rows exist; they may be repeated measurements or true duplicates and cannot be told apart.
  - Scores are subjective, and no information on grape type, brand or price is included.
  - Only Vinho Verde wines from one region and period are covered, so results may not generalise to other wines.
  - Red and white wines are tasted and produced differently, and are pooled here.

## 3. Data cleaning plan
1. Add column names; check types and missing values (expected none).
2. Drop exact duplicate rows so identical samples cannot end up in both training and test sets.
3. Build the binary target `good` (quality >= 7) and check the class balance.
4. Keep outliers (they are valid measurements); handle skew with transforms instead of deleting rows.

## 4. Feature engineering plan
- `is_red` indicator for wine type.
- `log1p` transform of skewed features: residual sugar, chlorides, free SO2, total SO2, sulphates.
- `free_so2_ratio` = free SO2 / total SO2.
- `acid_ratio` = volatile acidity / fixed acidity.
- Standardise all features (zero mean, unit variance) inside the model pipeline for KNN, fitting the scaler on training data only.

## 5. Models and why
- **Baseline (majority class):** shows how much a model must beat; with 81% not-good wines, accuracy alone is misleading.
- **K-Nearest Neighbours:** a simple, intuitive distance-based model we covered in class; sensitive to feature scale, which makes the scaling and feature steps matter. Tune `k` (1-31) and uniform vs distance weights.
- **Random Forest:** the strongest performer in earlier studies (Er & Atasoy 2016; Zeng 2023), handles non-linear effects and interactions, needs no scaling, and gives feature importances. Use class-balanced weights and tune depth and leaf size.
- Tuning uses 5-fold stratified cross-validation on the training set only; a stratified 80/20 train/test split is made first.

## 6. Evaluation metrics and why
- **Primary: F1 score for the good class,** balancing precision (how many predicted good wines are really good) and recall (how many good wines are found). It suits imbalanced data.
- **PR-AUC (average precision):** summarises precision and recall across thresholds, again focused on the minority class.
- **Also reported:** precision, recall, ROC-AUC, accuracy, and confusion matrices. Accuracy is shown for context only, because a model that always says "not good" would score about 81%.
