### Q1: Generalization

**Define generalization**. Generalization is a model's ability to make accurate predictions on new data it wasn't trained on, not just the data it already saw. The whole point of building a model isn't to memorize the past, it's to predict the future.
What does it mean to generalize well? A model generalizes well when its performance on unseen data (test set, or new customers) is close to its performance on training data. Low train error paired with high test error means the model learned patterns specific to the training set that don't hold up elsewhere.

Steps to maximize generalization:

- Train/test split: hold out a portion of data the model never sees during training, so I get an honest read on performance.
- Cross-validation: split training data into k folds, rotate which fold is used for validation, and average the results. This gives a more reliable performance estimate than a single split and helps catch a model that got lucky (or unlucky) with one particular split.
- Regularization: penalize model complexity (e.g., L1/L2 for linear models, max_depth for trees) so the model doesn't chase noise in the training data.
- Also: make sure train/test data is representative of the real population, and re-validate periodically since customer behavior drifts over time.

Business impact example: If a churn model overfits to historical data, say it latches onto a quirky pattern like "customers who signed up in March churn less", it'll confidently mis-flag or miss real at-risk customers going forward. Retention teams might waste budget on offers for customers who were never going to churn, while actual at-risk customers slip through un-targeted. That's a direct hit to both cost and revenue.

### Q2: Bias/Variance

Bias vs. variance:

- Bias is error from overly simplistic assumptions, the model isn't flexible enough to capture the real pattern in the data.
- Variance is error from being too sensitive to the training data, the model captures noise along with signal, so it swings wildly with different training sets.
- Total error is roughly bias² + variance + irreducible error, so both need to be balanced, not just minimized individually.

Underfitting vs. overfitting:

- Underfitting (high bias): the model is too simple, performs poorly on both train and test data (e.g., a decision tree with max_depth=1 predicting churn based on one shallow rule).
- Overfitting (high variance): the model is too complex, performs great on train data but poorly on test data, it's memorized noise instead of learning the underlying trend.

Detecting over/underfitting: Compare train vs. test (or cross-validation) accuracy.

- Train accuracy high, test accuracy much lower → overfitting.
- Both train and test accuracy are low and similar → underfitting.
- Learning curves (accuracy vs. training set size) are also useful, a big persistent gap between train and validation curves signals variance; both curves plateauing at low accuracy signals bias.

Fixes:

- High variance (overfitting): simplify the model (lower max_depth), add regularization, gather more training data, use ensemble methods like random forests/bagging to average out noise.
- High bias (underfitting): increase model complexity (more features, deeper tree), reduce regularization, engineer better features.

### Q3: Hyperparameter Tuning

Parameters vs. hyperparameters: Parameters are values the model learns from data during training (e.g., the split thresholds a decision tree learns). Hyperparameters are settings I choose before training that control how the model learns (e.g., max_depth), they aren't learned from the data itself.
Tuning process:

1. Pick a baseline model and hyperparameter ranges to search.
2. Use grid search (exhaustively tries every combination) or random search (samples combinations, faster for large search spaces) to explore hyperparameter values.
3. Wrap the search in cross-validation so each combination is scored on multiple train/validation splits, not just one, this keeps me from picking hyperparameters that just got lucky on a single split.
4. Select the combination with the best average cross-validation score, then do a final check on the held-out test set to confirm it generalizes.

Two hyperparameters:

- max_depth: controls how deep the tree can grow. Deeper trees can capture more complex patterns (lower bias) but risk memorizing noise (higher variance). Lowering max_depth reduces overfitting; raising it too much causes overfitting. If it's too low, it causes underfitting.
- min_samples_leaf: sets the minimum number of samples required at a leaf node. Higher values force the tree to generalize more (each leaf represents a broader group), reducing variance/overfitting. Too high, and the tree can't capture real distinctions in the data, causing underfitting.
