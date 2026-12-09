# Project Proposal: Predicting Wine Quality from Physicochemical Properties

## 1. Research question
Can the physicochemical properties of a Portuguese Vinho Verde wine (acidity, sugar, sulfur dioxide, pH, alcohol, etc.) be used to classify it as a **good** wine (expert quality score >= 7) versus an **average or poor** wine (score <= 6)?

Secondary question: which features matter most for the classification, and does a k-Nearest Neighbors (KNN) classifier, which requires feature scaling, perform competitively with a tree-based model such as Random Forest?

**Technique:** supervised classification (KNN as the main model, Random Forest as a comparison).

## 2. Dataset
- **Name:** Wine Quality (red and white Vinho Verde wine)
- **Source:** UCI Machine Learning Repository
- **Link:** https://archive.ics.uci.edu/dataset/186/wine+quality
- **Creators:** P. Cortez, A. Cerdeira, F. Almeida, T. Matos and J. Reis (University of Minho and the Viticulture Commission of the Vinho Verde Region, 2009)
- **Size:** 1,599 red and 4,898 white samples, 11 continuous input features, no missing values
- **Target:** `quality`, the median score (0-10) of at least three wine experts. I will convert it to a binary label (good vs. not good).
- **Known issue:** the classes are imbalanced (far more average wines than excellent ones), so I will report precision, recall and F1 in addition to accuracy.

## 3. Two-source scan of existing work
1. **Cortez, P., Cerdeira, A., Almeida, F., Matos, T., & Reis, J. (2009).** *Modeling wine preferences by data mining from physicochemical properties.* Decision Support Systems, 47(4), 547-553. The original paper that created the dataset. It modeled quality as a regression problem and found that a support vector machine outperformed multiple regression and a neural network. It also used sensitivity analysis to rank the importance of the inputs. *Relevance:* it establishes that physicochemical tests carry real signal about quality, and gives a baseline I can compare against (although I use classification rather than regression).
2. **Er, Y., & Atasoy, A. (2016).** *The Classification of White Wine and Red Wine According to Their Physicochemical Qualities.* International Journal of Intelligent Systems and Applications in Engineering (IJISAE), 4(Special Issue), 23-26. This study applied k-NN, Random Forests and Support Vector Machines to the same data and reported that Random Forests gave the most successful classification. *Relevance:* it directly motivates my choice of comparing KNN with Random Forest, and suggests Random Forest is a strong benchmark to beat.

**Gap / contribution:** both studies are on the same data; I will focus on a clear binary "good wine" task with standardized features, tuning k by cross-validation, and an honest evaluation on imbalanced classes.

## 4. Planned approach
1. Download and inspect the data; check class balance.
2. Create the binary target; split into train/test sets (stratified).
3. Standardize features (fit on training data only).
4. Tune k for KNN with cross-validation; train a Random Forest for comparison.
5. Evaluate with accuracy, precision, recall, F1 and a confusion matrix.
