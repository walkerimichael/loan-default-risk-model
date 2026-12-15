# Loan Default Risk Model

**Live dashboard:** [Loan Default Risk Dashboard](https://public.tableau.com/views/LoanDefaultRisk_17973777576140/Dashboard1)

Predicting which loan applicants are likely to default, using the Home Credit Default Risk dataset from Kaggle. This is the kind of problem banks and lenders face when deciding who to approve and how to price risk.

**Note:** The data comes from Home Credit, a consumer lender. It is not data from any specific US bank, and findings should not be assumed to apply to one.

## Business Question
Which applicant characteristics are linked to loan default, and how well can we rank applicants by risk?

## Data
- 307,511 loan applications, 122 columns
- About 8% of loans defaulted

## Key Findings
- **Education matters:** Default rates fall as education rises, from about 10.9% (lower secondary) to 1.8% (academic degree).
- **Small groups are unreliable:** Some income categories (e.g., maternity leave, 5 people) had extreme default rates but too few borrowers to trust.
- **Model results (AUC):**
  - Logistic regression baseline: 0.722
  - LightGBM: 0.744
- **Most-used features:** External credit scores (EXT_SOURCE_1/2/3) and loan amount were the most heavily used by the model.

## Methods
Python (pandas, scikit-learn, LightGBM, matplotlib). Missing values were filled with the median, and a placeholder value in the employment-days column was treated as missing. Data was split 80/20 into training and test sets.

## Limitations
- Feature importance shows what the model used, not what causes default.
- Only 8 features were used, so there is room to improve.
- Results are not tied to any one US lender.

## Next Steps
- Add more features and tune the models
- Repeat the analysis on US loan data (Lending Club)
- Build an auto-updating dashboard
