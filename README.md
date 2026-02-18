# Customer_Churn_Prediction-
Profit-Aware & Explainable Customer Churn Prediction
Cost-Sensitive XGBoost with CLV Weighting & SHAP

Accuracy: 96.35% | ROC-AUC: 0.9924

Built a profit-aware churn prediction system for banking customers that goes beyond traditional accuracy-based models.
The model handles class imbalance (16% churn rate) and prioritizes high-value customers using Customer Lifetime Value (CLV)–based weighting.
The objective is not just predicting churn but also identifying high-value churners for targeted retention strategies.

Key Innovation
=
Cost-sensitive XGBoost using scale_pos_weight
CLV-based sample weighting
Weighted binary cross-entropy optimization
SHAP Explainability for feature-level insights


Performance 
=
Accuracy	96.35%

Precision	85.35%

Recall	93.23%

F1-Score	89.12%

ROC-AUC	0.9924

1) High Recall ensures most churners are identified
2) Very high ROC-AUC shows strong class separation
3) Designed for business impact, not just statistical performance

Confusion matrix and SHAP plot
=
(https://github.com/user-attachments/files/25389259/Customer_Churn_Prediction_Outcomes.pdf)


Tech Stack
=
Python • Pandas • Scikit-learn • XGBoost • SHAP • Matplotlib • Seaborn

Contributors
=
Aadya Vaid 

Devica Vasan 
