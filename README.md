# Workspace Rental Price Tier Prediction

IIT Madras Machine Learning Practice project predicting workspace rental price tiers across four classes, evaluated with macro F1.
Kaggle leaderboard score: 0.71387.
Feature engineering adds operator and zone frequencies, operator listing counts and mean seats, zone and metro coordinate medians, and facility features.
Out-of-fold target encoding is used for `operator_ref` and `zone`; test-like validation groups `operator_ref` with seed 42 and keeps duplicate feature rows together.
The notebook compares logistic regression, random forest, XGBoost and LightGBM, then blends tuned LightGBM and XGBoost probabilities.
