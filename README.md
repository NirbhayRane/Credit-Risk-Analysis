# Credit Risk Analysis

This project looks at consumer loan data to find out which customers are likely to have trouble repaying a loan, checks whether those patterns are real using statistical tests, and turns the results into practical lending recommendations.

## The Problem

A consumer lending company often lends to people with little or no credit history. If it lends to someone who then fails to repay, it loses money. If it turns away someone who would have repaid, it loses business. The aim here is to help the company tell these customers apart, so it can cut down on bad loans without rejecting good customers.

## The Data

| File | What it contains | Size |
|---|---|---|
| `credit_risk_applicants.csv` | Current loan applicants, one row per customer. `TARGET` is 1 if the customer had trouble repaying and 0 if they repaid on time | 307,511 rows × 122 columns |
| `credit_risk_previous_loans.csv` | Earlier loan applications made by the same customers, linked by `SK_ID_CURR` | 1,670,214 rows × 37 columns |
| `credit_risk_metadata.csv` | A short description of every column, used as a reference | 160 rows × 4 columns |

GitHub does not accept files larger than 100 MB, so the two large raw files and the cleaned data are stored here as `.zip` files. Unzip them in the same folder before running the notebooks (see How to Run).

## Project Structure

```
├── raw_data/                          # original data
│   ├── credit_risk_applicants.zip     # unzip to credit_risk_applicants.csv
│   ├── credit_risk_previous_loans.zip # unzip to credit_risk_previous_loans.csv
│   └── credit_risk_metadata.csv
├── clean_data/                        # cleaned data created by notebook 01
│   └── app_clean.zip                  # unzip to app_clean.csv
├── notebooks/
│   ├── 01_Data_Cleaning.ipynb
│   ├── 02_EDA.ipynb
│   └── 03_Hypothesis_Testing.ipynb
├── Credit_Risk_Analysis_Report.pdf    # the full project report
├── Credit_Risk_Presentation.pptx      # 13-slide presentation of the findings
├── Problem Statement.docx             # the original case study brief
├── requirements.txt
└── README.md
```

## How to Run

1. Install the libraries:
   ```bash
   pip install -r requirements.txt
   ```
2. Unzip the data files in place:
   ```bash
   cd raw_data && unzip credit_risk_applicants.zip && unzip credit_risk_previous_loans.zip && cd ..
   cd clean_data && unzip app_clean.zip && cd ..
   ```
   The cleaned file is optional – running notebook 01 creates it again from the raw data.
3. Open the notebooks in VS Code or Jupyter and run them in order:
   1. `01_Data_Cleaning.ipynb` – cleans the data and saves `clean_data/app_clean.csv`
   2. `02_EDA.ipynb` – explores the cleaned data with charts
   3. `03_Hypothesis_Testing.ipynb` – runs the statistical tests and gives the recommendations

## What Was Done

### 1. Data Cleaning
We removed 45 columns that were more than 40% empty, most of them building details stored three times over. Missing job titles were filled with "Unknown", and small gaps in number columns were filled with the median.

The employment column showed about 1,000 years in the same job for 55,374 customers. Almost all of them were pensioners, so this was a dummy value; we replaced it with a blank and kept a column to remember which customers it applied to. Extreme incomes and loan amounts were capped at the 99th percentile rather than deleted, since they belong to real customers.

Each customer's earlier applications were summarised into one row (how many they made and how many were refused) and added to the main table. The final dataset has 307,507 customers and 88 columns.

### 2. Exploratory Data Analysis
We looked at each important column on its own, then compared the default rate across groups of customers, then combined factors with scatter plots and heatmaps, and finally checked correlations between the number columns.

### 3. Hypothesis Testing
All tests were run at a 95% confidence level (level of significance 0.05).

| Question | Test | Result |
|---|---|---|
| Do defaulters earn less? | Two-sample z-test | Yes, but only slightly – about 4% less |
| Do men and women default at different rates? | Two-proportion z-test | Yes – men 10.1%, women 7.0% |
| Is education linked to default? | Chi-square test | Yes – more education, lower risk |
| Are past loan refusals linked to default? | Chi-square test | Yes – 10.3% compared with 7.0% |
| Is the company's default rate above the industry benchmark? | One-proportion z-test | Yes – 8.07% compared with an assumed 7% |

## Key Findings

- About 8 in every 100 customers (8.07%) had trouble repaying, so groups are compared by their default rate rather than by counts.
- The external credit scores were the clearest warning sign: customers who defaulted scored lower on all three.
- Younger customers defaulted far more often – 11.4% in their 20s compared with 4.9% in their 60s.
- Low-skill labourers had the highest default rate (17.2%), while accountants had the lowest (4.8%).
- People renting or living with their parents defaulted more often than home owners.
- Loans of 3–6 lakh were the riskiest, while very large loans were the safest.
- Income on its own made only a small difference.

## Recommendations

- Make the external credit scores a key part of every lending decision, and look more closely at customers who were refused before.
- Use the higher- and lower-risk customer profiles to decide how carefully an application is checked, not whether it is approved.
- Set interest rates according to risk, or start riskier customers with a smaller loan.
- Make occupation a required field and ask riskier applicants for proof of income.
- Verify employment for people who are new to their job, and check pensioners' pension income instead.

## Tools

Python, pandas, NumPy, Matplotlib, Seaborn, SciPy, statsmodels and Jupyter.
