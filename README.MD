# Bank Customer Churn Prediction Analysis

## Business Problem

This project addresses a critical challenge in the banking industry: **customer churn prediction**. Customer churn, or the loss of customers to competitors, represents a significant financial risk for banks. The cost of acquiring new customers is typically 5-25 times higher than retaining existing ones, making churn prediction and prevention a top priority for financial institutions.

### Key Business Questions:
- Which customers are most likely to leave the bank?
- What are the key factors driving customer churn?
- How can the bank proactively identify at-risk customers and implement retention strategies?
- Are there geographical differences in churn patterns that require targeted approaches?

## Dataset Overview

The analysis is based on a comprehensive dataset containing **10,000 customer records** with the following key features:

- **Customer Demographics**: Age, Gender, Geography (France, Germany, Spain)
- **Financial Profile**: Credit Score, Balance, Estimated Salary, Number of Products
- **Engagement Metrics**: Tenure, Is Active Member, Has Credit Card
- **Service Quality**: Satisfaction Score, Complaints, Card Type
- **Loyalty Program**: Points Earned
- **Target Variable**: Exited (1 = churned, 0 = retained)

## Methodology

### 1. Exploratory Data Analysis (EDA)
- **Data Quality Assessment**: Verified no missing values or duplicates
- **Descriptive Statistics**: Analyzed differences between churned and retained customers
- **Geographical Analysis**: Examined churn patterns across France, Germany, and Spain
- **Correlation Analysis**: Identified key relationships between variables

### 2. Feature Engineering
- **Gender Encoding**: Converted categorical gender to binary (Male=1, Female=0)
- **Age Binning**: Tested both continuous and binned age variables
- **Variable Selection**: Identified most predictive features through correlation analysis

### 3. Model Development
- **Algorithm**: Logistic Regression with L2 regularization
- **Data Preprocessing**: StandardScaler for feature normalization
- **Train-Test Split**: 70-30 split with stratified sampling to maintain class balance
- **Model Comparison**: Tested multiple feature combinations to optimize performance

### 4. Model Evaluation
- **Metrics**: Accuracy, ROC AUC, Confusion Matrix
- **Cross-validation**: Stratified sampling to ensure representative evaluation

## Key Findings

### 1. Overall Churn Rate
- **20.37%** of customers churned (2,038 out of 10,000)
- **79.63%** of customers were retained

### 2. Critical Churn Drivers

#### Age as Primary Predictor
- **Churned customers**: Average age of 44.8 years
- **Retained customers**: Average age of 37.4 years
- Age shows the strongest correlation with churn probability

#### Account Balance Impact
- **Churned customers**: Higher average balance (€91,109)
- **Retained customers**: Lower average balance (€72,743)
- Suggests high-balance customers may be more likely to switch for better rates

#### Activity Level
- **Churned customers**: 36% were active members
- **Retained customers**: 55% were active members
- Inactive customers are significantly more likely to churn

#### Gender Differences
- **Female customers**: Higher churn rate (44.1% of churned customers)
- **Male customers**: Lower churn rate (57.2% of retained customers)

### 3. Geographical Variations

#### Germany: Highest Churn Risk
- **32.44% churn rate** (double the rate of other countries)
- **France**: 16.17% churn rate
- **Spain**: 16.67% churn rate

#### Country-Specific Insights
- **Germany**: Higher average balances but less responsive to loyalty programs
- **France & Spain**: Similar churn patterns and customer behavior
- **Card Type Impact**: Diamond cardholders show higher churn rates across all countries

### 4. Model Performance

#### Final Model (Selected Variables)
- **Accuracy**: 81.23%
- **ROC AUC**: 77.6%
- **Key Features**: Age, IsActiveMember, Gender, EstimatedSalary, Balance, NumOfProducts

#### Model Comparison
| Model | Accuracy | AUC | False Negatives |
|-------|----------|-----|-----------------|
| Age Only | 78.23% | 75.4% | 592 |
| All Variables | 81.27% | 77.4% | 508 |
| **Selected Variables** | **81.23%** | **77.6%** | **507** |

## Business Recommendations

### 1. Immediate Actions
- **Target High-Risk Segments**: Focus on customers aged 40+ with high balances
- **Geographic Strategy**: Implement specialized retention programs for German market
- **Activity Monitoring**: Develop engagement programs for inactive customers

### 2. Retention Strategies
- **Age-Based Programs**: Create targeted offers for older customers
- **Balance Tiers**: Develop premium services for high-balance customers
- **Gender-Specific Approaches**: Design retention campaigns addressing female customer needs

### 3. Product Optimization
- **Card Type Review**: Reassess Diamond card benefits and costs
- **Loyalty Program Enhancement**: Improve point-based incentives, especially for German market
- **Service Quality**: Address complaint patterns to prevent churn

### 4. Predictive Implementation
- **Early Warning System**: Deploy model to identify at-risk customers
- **Intervention Triggers**: Set up automated alerts for high-probability churn cases
- **Regular Monitoring**: Update model with new data to maintain accuracy

## Technical Implementation

### Dependencies
```python
pandas
numpy
matplotlib
seaborn
scikit-learn
statsmodels
```

### Model Deployment
The final logistic regression model can be deployed using the selected features:
- Age
- IsActiveMember
- Gender
- EstimatedSalary
- Balance
- NumOfProducts

### Files Structure
```
├── code/
│   └── banking_data.ipynb          # Complete analysis notebook
├── data/
│   ├── input/
│   │   └── Customer-Churn-Records.csv
│   └── output/                     # Model outputs and visualizations
├── dashboards/
│   └── bank.twbx                   # Tableau dashboard
└── README.md                       # This documentation
```

## Future Enhancements

1. **Advanced Modeling**: Test ensemble methods (Random Forest, XGBoost)
2. **Feature Engineering**: Create interaction terms and polynomial features
3. **Real-time Scoring**: Implement streaming prediction pipeline
4. **A/B Testing**: Validate retention strategies with controlled experiments
5. **Customer Segmentation**: Develop detailed personas for targeted marketing

---

*This analysis provides a data-driven foundation for reducing customer churn and improving retention strategies in the banking sector.*
