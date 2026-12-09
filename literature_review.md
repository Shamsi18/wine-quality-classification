# Literature Review

Summaries of five sources related to predicting wine quality from physicochemical measurements.

## 1. Cortez, P., Cerdeira, A., Almeida, F., Matos, T., & Reis, J. (2009)
*Modeling wine preferences by data mining from physicochemical properties.* Decision Support Systems, 47(4), 547-553.

This is the paper that created the Vinho Verde dataset I use. The authors predicted expert taste scores from lab tests using multiple regression, a neural network and a support vector machine, and the SVM gave the best results. They also measured how much each input variable mattered, which supports my interest in feature importance.

## 2. Er, Y., & Atasoy, A. (2016)
*The Classification of White Wine and Red Wine According to Their Physicochemical Qualities.* International Journal of Intelligent Systems and Applications in Engineering, 4(Special Issue), 23-26.

The authors treated quality as a classification problem on the same data and compared k-nearest neighbours, random forests and support vector machines. Random forests classified the wines best. This is why I chose KNN and Random Forest as my two models.

## 3. Zaza, S., Atemkeng, M., & Hamlomo, S. (2023)
*Wine feature importance and quality prediction: A comparative study of machine learning algorithms with unbalanced data.* arXiv:2310.01584. https://arxiv.org/abs/2310.01584

This study works on the red wine data and compares decision trees, random forests, gradient boosting, KNN and SVM while paying attention to the uneven class sizes and which features matter most. The authors report that the SVM had the best accuracy, about 96%. It reminds me that accuracy can look high when classes are imbalanced, so I should report F1 and precision-recall metrics too.

## 4. Zeng, M. (2023)
*The classification of red wine quality based on machine learning techniques.* Proceedings of SPIE, 2023. https://repository.arizona.edu/handle/10150/674467

Zeng built KNN, XGBoost, SVC and random forest classifiers for red wine, and the random forest had the highest accuracy. The paper concludes that more sulphates and alcohol go with better quality, while less volatile acidity also helps. These directions give me something concrete to compare against my own feature importance results.

## 5. UCI Machine Learning Repository: Wine Quality dataset page
Cortez et al. (2009). Wine Quality [Dataset]. https://archive.ics.uci.edu/dataset/186/wine+quality

The dataset documentation points out that the classes are ordered and not balanced, because there are far more average wines than excellent or poor ones. It also notes that some input variables may not be relevant and suggests trying feature selection and outlier detection. I use these notes to justify the binary "good wine" target, stratified splitting, and a closer look at which features matter.

## How this informs my project
Earlier work shows that random forests and SVMs tend to do well and that alcohol, volatile acidity and sulphates matter. The papers use accuracy a lot, so I focus on F1 and PR-AUC for the minority "good" class and compare KNN (needs scaling) with Random Forest on a combined red and white dataset.
