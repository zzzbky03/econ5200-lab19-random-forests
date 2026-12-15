# Tree-Based Models: Random Forests, XGBoost and SHAP

## Objective
I compared tree-based models on California Housing, fixed a flawed model comparison, and checked what really drives a boosted model's predictions.

## Methodology
- Found a bug in an analyst's model comparison: the random forest was scored on its training rows, while the single tree and Ridge were scored on the test rows. I rescored all three on the test rows.
- Explained why a feature-importance ranking cannot support a policy recommendation, and compared impurity importance (MDI) on the training rows with permutation importance on the test rows.
- Tuned the random forest's max depth and max features by 3-fold cross-validation, then compared it with XGBoost on the test rows using RMSE and R².
- Computed SHAP values for XGBoost and summarised each feature by its mean absolute SHAP value and the direction of its effect.
- Wrote my own prompt asking an AI for a function that summarises SHAP values, and checked its output against my own numbers.

## Key Findings
- The analyst reported R² 0.9735 for the random forest. Scored correctly on the test rows, it is 0.8046, against 0.6228 for a single tree and 0.5759 for Ridge. The forest still wins, but by much less than reported.
- After tuning, the forest reached a test R² of 0.8094, and XGBoost reached 0.8339, the best of the models.
- The feature that moved XGBoost's predictions most was Latitude.
- The AI's function needed only 1 round: all 16 numbers matched mine, in the same order, and it also passed on a second XGBoost model and a random forest with renamed columns.
