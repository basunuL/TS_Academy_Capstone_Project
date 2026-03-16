Bank Marketing Campaign Analysis & Prediction

This repository contains a comprehensive analysis and predictive modeling workflow for the UCI Bank Marketing dataset. The project focuses on understanding client behavior and predicting term deposit subscriptions (y) based on customer demographics, campaign interactions, and macroeconomic indicators.

Project Overview

Objective: Predict which clients will subscribe to a term deposit and extract actionable insights for marketing optimization.

Dataset: UCI Bank Marketing Dataset (2010–2013, Portugal).

Key Features:

Customer demographics: age, job, marital status, education.

Campaign information: number of contacts, previous interactions, call duration.

Economic indicators: euribor3m, consumer confidence index, CPI, employment rate.

Temporal info: month, day_of_week.

Exploratory Data Analysis (EDA) Highlights

Age & Job Patterns: Subscription probability is U-shaped by age; students and retirees show the highest conversion rates.

Campaign Efficiency: Most successful subscriptions occur within 1–3 contacts; repeated calls show diminishing returns.

Call Duration: Longer calls strongly correlate with subscriptions but are leakage-prone for real-time predictions.

Education & Marital Status: Higher education and retired status provide modest improvements in conversion likelihood.

Seasonality & Macro Effects: Certain months (May, October) and economic conditions (low Euribor, high confidence) significantly influence success rates.

Modelling

Algorithms Used:

Logistic Regression

Random Forest

XGBoost

Performance Metrics (Balanced & SMOTE Applied):

Logistic Regression: ROC-AUC 0.9238

Random Forest: ROC-AUC 0.9488

XGBoost: ROC-AUC 0.9469

Top Predictors:

Call duration (post-call feature)

Previous campaign success

Month of contact

Macro-economic indicators

Demographics: age, job, education

Operational Takeaways

Avoid leakage features (call duration) in production models.

Target high-ROI segments: young adults (18–30), students, and retirees (60+).

Limit contacts per client to 3–5 to reduce inefficiency.

Leverage macro conditions and prior campaign success for improved targeting.

Model Limitations

External factors like economic shifts, competitor actions, and regulations are not fully captured.

Assumes historical patterns continue and structural breaks are minimal.

Models may overestimate performance if post-call features are used in real-time prediction.

Future Improvements

Incorporate external regressors (economic forecasts, competitor behavior).

Explore advanced ensembles or neural network models (XGBoost, Random Forest, LSTM).

Continuous retraining to adapt to evolving client behavior.
