
# Fraud.ly - Health Insurance Fraud Prediction Model

Fraud.ly is a health insurance fraud detection project that leverages data analytics, machine learning, and anomaly detection to identify suspicious Medicare billing patterns and prioritize high-risk providers for further investigation.

**Live Demo:** [Explore Fraud.ly](https://avayuen.github.io/fraud.ly/)

## AI-Powered Investigation Workflow

The Fraud.ly platform integrates predictive modeling with a five-agent AI workflow to support fraud-risk assessment, evidence-based investigation, and human review.

| Agent | Role |
| --- | --- |
| **CUSTODIAN** | Validates and standardizes input data. |
| **EXAMEN** | Generates fraud-risk predictions using the XGBoost model. |
| **SCRIBE** | Generates investigation narratives supported by SHAP evidence. |
| **COUNSEL** | Evaluates alternative explanations and presents the provider's perspective. |
| **AUDITOR** | Verifies generated claims and flags unsupported findings for correction or human review. |

## Key Findings

| Metric | Result |
| --- | ---: |
| Healthcare Providers Analyzed | 5,410 |
| High-Risk Providers Identified | 717 |
| Providers Classified as High Risk | 13.3% |
| Anomalous Providers Identified | 271 |
| High-Risk and Anomalous Providers | 226 |

*Fraud-risk predictions indicate potential fraud and do not confirm that fraudulent activity has occurred.*

## Tools & Technologies

- **Programming:** Python
- **Data Analysis:** Pandas, NumPy
- **Data Visualization:** Tableau, Matplotlib, Seaborn
- **Machine Learning:** XGBoost, Scikit-learn, Imbalanced-learn
- **Generative AI:** Large Language Models (LLMs)
- **Development Environment:** Visual Studio Code (VS Code)

## Dataset

**Source:** [Healthcare Provider Fraud Detection Analysis — Mendeley Data](https://doi.org/10.17632/gsn2hyty37.1)

The project utilizes four datasets containing Medicare claims, beneficiary information, and provider-level potential fraud labels.

| Dataset | Description |
| --- | --- |
| `Train.csv` | Provider IDs and potential fraud labels |
| `Train_Inpatientdata.csv` | Inpatient claims and reimbursement information |
| `Train_Outpatientdata.csv` | Outpatient claims and reimbursement information |
| `Train_Beneficiarydata.csv` | Demographics, chronic conditions, and Medicare coverage information for 138,556 beneficiaries |

## Methodology

### Data Cleaning & Preprocessing

- Cleaned, merged, and validated multiple healthcare datasets.
- Handled missing values and standardized data formats.
- Aggregated claim-level records into provider-level datasets.

### Exploratory Data Analysis & Feature Engineering

- Analyzed reimbursement patterns, claim frequencies, and provider behavior.
- Investigated differences between providers flagged and not flagged for potential fraud.
- Engineered features related to claim duration, reimbursement amounts, and billing patterns.
- Selected 15 features for the final predictive model.

### Machine Learning & Anomaly Detection

- Developed and evaluated multiple classification models, including Logistic Regression, Random Forest, SVM, and XGBoost.
- Applied cross-validation, hyperparameter tuning, and classification threshold optimization.
- Implemented Isolation Forest to identify anomalous provider behavior.
- Combined fraud-risk predictions and anomaly detection results to prioritize providers for further investigation.

## Model Performance

XGBoost was selected as the final fraud classification model, achieving the following results on the held-out test set:

| Evaluation Metric | Score |
| --- | ---: |
| Accuracy | 93.5% |
| Precision | 60.7% |
| Recall | 87.1% |
| F1 Score | 71.5% |
| ROC-AUC | 0.973 |
| PR-AUC | 0.797 |

## Tableau Dashboard

The Tableau dashboard visualizes provider risk levels, anomaly detection results, and healthcare billing patterns to communicate analytical findings and support data-driven decision-making.

![Fraud.ly Tableau Dashboard](fraud.ly_dashboard.png)

## Repository Contents

| File | Description |
| --- | --- |
| `healthcare_fraud_analysis.ipynb` | Data preprocessing, EDA, feature engineering, and machine learning |
| `index.html` | Interactive Fraud.ly web application |
| `tableau_dashboard.png` | Tableau dashboard screenshot |
| `data/final_provider_risk_tableau.csv` | Final XGBoost provider-risk predictions |
| `data/final_provider_risk_and_anomaly_tableau.csv` | Provider-risk and anomaly detection results for inpatient analysis |
| `data/provider_level_inpatient_data.csv` | Engineered inpatient provider-level dataset |
| `data/xgboost_feature_importance.csv` | XGBoost feature importance scores |

## Acknowledgments

Developed as a collaborative capstone project for the **NYC Tech Talent Pipeline Residency (TTPR).**

**Team Members:** Ava Yuen, Angelina Sidorov, Sewa Sonubi, Khazratjon Amonov
