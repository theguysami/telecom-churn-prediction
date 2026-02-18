# 📊 Telecom Customer Churn Prediction

Predicting customer churn for a telecommunications company using machine learning — helping businesses identify at-risk customers before they leave.

![Python](https://img.shields.io/badge/Python-3.12-blue?logo=python)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-ML-orange)
![XGBoost](https://img.shields.io/badge/XGBoost-Gradient%20Boosting-red)
![Accuracy](https://img.shields.io/badge/Accuracy-83%25-success)
![Status](https://img.shields.io/badge/Status-Complete-brightgreen)

---

## 🎯 Project Overview

Customer churn costs telecom companies 5–10x more than customer retention. This project builds an end-to-end machine learning pipeline to predict which customers are likely to cancel their subscription, enabling proactive retention strategies.

### Key Results
- **Best Model**: XGBoost with **83% accuracy** and **0.88 ROC-AUC**
- **Improvement**: +11% over baseline (no model)
- **Business Impact**: Identifies high-risk customers for targeted retention

---

## 📁 Project Structure

```
telecom-churn-prediction/
│
├── telecom_churn_prediction.ipynb   # Main analysis notebook
├── Telco_customer_churn.xlsx        # Dataset
├── requirements.txt                  # Python dependencies
├── ML_PROJECT_EXPLANATION_GUIDE.md  # Detailed documentation
└── README.md                         # This file
```

---

## 🛠️ Tech Stack

| Technology | Purpose |
|------------|---------|
| **Python 3.12** | Programming language |
| **Pandas & NumPy** | Data manipulation |
| **Scikit-learn** | ML models, preprocessing, evaluation |
| **XGBoost** | Gradient boosting classifier |
| **SMOTE** (imbalanced-learn) | Class imbalance handling |
| **Matplotlib & Seaborn** | Data visualization |
| **MySQL & SQLAlchemy** | Database integration |

---

## 🚀 Getting Started

### Prerequisites
- Python 3.10+
- MySQL Server
- Jupyter Notebook

### Installation

1. **Clone the repository**
```bash
git clone https://github.com/theguysami/telecom-churn-prediction.git
cd telecom-churn-prediction
```

2. **Install dependencies**
```bash
pip install -r requirements.txt
```

3. **Set up MySQL database**
- Import the dataset into MySQL
- Update database credentials in the notebook (Cell 2)

4. **Run the notebook**
```bash
jupyter notebook telecom_churn_prediction.ipynb
```

---

## 📊 Dataset

**Source**: Telco Customer Churn (Kaggle)  
**Rows**: 7,032 customers → 6,681 after cleaning  
**Features**: 26 features → 36 after encoding  
**Target**: Churn (0 = Retained, 1 = Churned)  
**Class Distribution**: 72.2% retained, 27.8% churned (imbalanced)

### Key Features
- Customer demographics (gender, age, dependents)
- Services subscribed (phone, internet, streaming)
- Account information (contract type, payment method, tenure)
- Billing details (monthly charges, total charges)

---

## 🔬 Methodology

### 1. Data Engineering Pipeline
```
Raw Data → MySQL Integration → Intentional Corruption → Systematic Cleaning
```

**Why corrupt data intentionally?**  
Real-world datasets are messy. To practice realistic data cleaning, I injected:
- Missing values (15% in senior citizens)
- Duplicates (75 rows)
- Outliers (200 corrupted charges)
- Format inconsistencies (mixed case)

### 2. Feature Engineering

Created 5 custom business metrics:

| Feature | Formula | Business Meaning |
|---------|---------|------------------|
| `Customer_Value` | Monthly Charges × Tenure | Total revenue generated |
| `Income_to_Charges_Ratio` | Monthly Income / Charges | Financial comfort level |
| `Tenure_Group` | Binned tenure months | Customer loyalty stage |
| `Value_Segment` | Binned monthly charges | Customer tier |
| `Is_Senior` | Binary senior citizen | Demographic flag |

### 3. Handling Class Imbalance

**Problem**: 72% retained vs 28% churned → model would predict "No Churn" for everyone  
**Solution**: SMOTE (Synthetic Minority Over-sampling Technique)
- Generated synthetic samples for minority class
- Applied only to training data (prevents data leakage)
- Balanced classes to 50/50 for training

### 4. Model Training & Tuning

Compared 3 models with hyperparameter optimization:

| Model | Method | Best Score |
|-------|--------|------------|
| Logistic Regression | GridSearchCV | ~80% accuracy, 0.84 AUC |
| Random Forest | GridSearchCV | ~82% accuracy, 0.87 AUC |
| **XGBoost** | **GridSearchCV** | **~83% accuracy, 0.88 AUC** ✅ |

**Validation**: 5-fold stratified cross-validation for reliability

---

## 📈 Results

### Model Performance

| Metric | Baseline | Best Model (XGBoost) | Improvement |
|--------|----------|----------------------|-------------|
| Accuracy | 72.2% | **83%** | **+11%** |
| ROC-AUC | 0.50 | **0.88** | **+76%** |
| Precision (Churned) | N/A | 0.72 | - |
| Recall (Churned) | N/A | 0.68 | - |

### Confusion Matrix Highlights
- **True Positives**: Correctly identified 68% of actual churners
- **False Negatives**: Missed 32% of churners (improvement target)
- **False Positives**: 28% — acceptable cost for retention calls

### Feature Importance (Top 5)
1. **Total Charges** — Long-term relationship indicator
2. **Customer_Value** — Custom engineered feature (validates approach!)
3. **Tenure Months** — Loyalty signal
4. **Monthly Charges** — Price sensitivity
5. **Contract Type** — Month-to-month contracts = highest risk

---

## 💡 Business Insights

### 1. **New Customers Churn Most**
- Customers in their first 12 months have the highest churn rate
- **Recommendation**: Onboarding incentives, 6-month loyalty check-ins

### 2. **Fiber Optic Service Quality Issue**
- Fiber customers churn significantly more than DSL
- **Recommendation**: Investigate fiber network quality and reliability

### 3. **Premium Segment at High Risk**
- High-value customers ($65+/month) show elevated churn
- **Recommendation**: Proactive VIP retention offers

### 4. **Month-to-Month Contracts = Red Flag**
- Customers without long-term contracts churn 3x more
- **Recommendation**: Incentivize annual contracts with discounts

---

## 🎓 Technical Highlights

### What Makes This Project Stand Out

✅ **MySQL Integration** — Data pipeline mirrors production environments  
✅ **Realistic Data Cleaning** — Intentionally corrupted then systematically cleaned  
✅ **Custom Feature Engineering** — Domain-specific business metrics  
✅ **SMOTE for Imbalance** — Proper handling without data leakage  
✅ **Hyperparameter Tuning** — GridSearchCV with 5-fold CV  
✅ **Multiple Models** — Systematic comparison of 3 algorithms  
✅ **Production Thinking** — Confusion matrix analysis prioritizing business cost  
✅ **Actionable Insights** — Business recommendations, not just metrics

---

## 🔮 Future Enhancements

- [ ] **SHAP Values** — Deeper model interpretability
- [ ] **Threshold Optimization** — Maximize business ROI vs accuracy
- [ ] **Time-Series Features** — Recent behavior trends (last 3 months)
- [ ] **Flask API** — Real-time scoring endpoint
- [ ] **A/B Testing Framework** — Measure retention campaign effectiveness
- [ ] **Customer Segmentation** — Tailored models per customer tier

---

## 📚 Documentation

For detailed technical explanations, interview preparation, and code walkthroughs, see:
- **[ML_PROJECT_EXPLANATION_GUIDE.md](ML_PROJECT_EXPLANATION_GUIDE.md)** — Comprehensive Q&A guide

---

## 👤 Author

**Sami**
- GitHub: [@theguysami](https://github.com/theguysami)
- LinkedIn: [Your LinkedIn](https://linkedin.com/in/yourprofile) <!-- Update this -->

---

## 🤝 Related Projects

Check out my other work:
- **[Telecom Database Project](https://github.com/theguysami/telecom-database-project)** — MySQL database with 800K+ records

---

## 📝 License

This project is open source and available under the [MIT License](LICENSE).

---

## 🙏 Acknowledgments

- Dataset: [Telco Customer Churn](https://www.kaggle.com/datasets/blastchar/telco-customer-churn) (Kaggle)
- Inspired by real-world churn challenges at telecommunications companies

---

⭐ **If you found this project helpful, please consider giving it a star!**

