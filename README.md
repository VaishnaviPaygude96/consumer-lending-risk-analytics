<div align="center">

# Consumer Lending Risk Insights

**Understanding the factors associated with loan repayment difficulties through data analysis and statistical testing.**

[Overview](#overview) · [Datasets](#datasets) · [Analysis](#analysis) · [Hypothesis Testing](#hypothesis-testing) · [Recommendations](#recommendations) · [Tools](#tools)

</div>

---

## Overview

Lending institutions need to understand whether applicants are likely to repay their loans on time. This project explores applicant information and previous loan history to identify patterns associated with payment difficulties.

The project uses **Python, Exploratory Data Analysis (EDA), and statistical hypothesis testing** to turn raw data into useful business insights.

**Target variable**

- `TARGET = 1` — Applicant experienced payment difficulties.
- `TARGET = 0` — Applicant repaid on time.

## Project objectives

- Understand applicant profiles and previous loan behaviour.
- Clean and prepare the datasets for analysis.
- Compare applicants with and without payment difficulties.
- Identify patterns in financial, demographic and previous-loan attributes.
- Apply statistical tests to investigate business questions.
- Present practical recommendations while considering data limitations and fairness.

## Datasets

| File | Description |
|---|---|
| `credit_risk_applicants.csv` | Applicant details, financial information and repayment outcome |
| `credit_risk_previous_loans.csv` | Previous loan application history |
| `credit_risk_metadata.csv` | Descriptions of dataset columns |

The applicant and previous-loan datasets are connected using `SK_ID_CURR`.

## Analysis

<details open>
<summary><strong>1. Data understanding and cleaning</strong></summary>

- Dataset shape, columns and data types
- Missing values and duplicate records
- Unusual values and data-quality checks
- Preparation of data for analysis

</details>

<details>
<summary><strong>2. Exploratory Data Analysis (EDA)</strong></summary>

- Applicant income, age and employment
- Credit amount and annuity
- Education and housing characteristics
- External credit score variables
- Defaulter vs. non-defaulter comparisons
- Previous loan application status
- Relationships between multiple applicant attributes

</details>

<details>
<summary><strong>3. Previous loan history</strong></summary>

Previous loan records are connected to current applicants using `SK_ID_CURR`. The analysis examines previous application outcomes, including approved and refused applications, and compares current repayment outcomes across applicant groups.

A previous rejection is treated as a factor to investigate—not as proof that an applicant will default.

</details>

## Hypothesis testing

The project investigates five questions:

| # | Business question | Test used |
|---:|---|---|
| 1 | Do applicants with payment difficulties have a different average income? | Two-sample Z-test for means |
| 2 | Does the repayment-difficulty proportion differ between gender groups? | Two-proportion Z-test |
| 3 | Is education associated with repayment outcome? | Chi-square test of independence |
| 4 | Do applicants with a previous loan rejection have a different current repayment-difficulty proportion? | Two-proportion Z-test |
| 5 | Is the observed repayment-difficulty proportion higher than a selected benchmark? | One-proportion Z-test |

The notebook contains the hypotheses, test calculations, p-values and interpretations. The benchmark used in question 5 should be verified for source and comparability before drawing an industry-level conclusion.

## Key areas explored

- Applicant financial profile
- Demographic and employment characteristics
- Credit amount and income patterns
- Previous loan application behaviour
- Relationships between applicant attributes
- Statistical evidence for selected business questions

## Recommendations

1. Consider multiple financial and repayment-related indicators when assessing credit risk.
2. Treat previous loan history as supporting information, not as an automatic rejection rule.
3. Review affordability by considering income, credit amount and repayment obligations together.
4. Monitor repayment patterns across relevant portfolio segments.
5. Review lending practices for fairness and unintended bias.
6. Validate findings on current and representative data before using them in policy decisions.

## Tools and technologies

- **Language:** Python
- **Data analysis:** Pandas, NumPy
- **Visualization:** Matplotlib, Seaborn
- **Statistics:** SciPy, Statsmodels
- **Environment:** Jupyter Notebook

## Project files

| File | Purpose |
|---|---|
| `Consumer_Lending_Risk_Insights_Problem_Statement_Aligned.ipynb` | Main notebook containing data preparation, EDA and hypothesis testing |
| `requirements.txt` | Required Python packages |
| `Consumer_Lending_Risk_Insights_Report.pdf` | Project report, if included in the repository |

*File names above should match the files uploaded to the repository.*

## How to use

1. Open the Jupyter Notebook in this repository.
2. Keep the three dataset CSV files available in the notebook environment.
3. Update the dataset file paths if required.
4. Run the notebook cells in order.

## Important notes

<details>
<summary><strong>Limitations and interpretation</strong></summary>

- Statistical association does not prove causation.
- A statistically significant result does not automatically mean the effect is important in business terms.
- The 1.1% benchmark used in the notebook needs a reliable source and a comparable definition of repayment difficulty.
- The notebook's saved individual test outputs and consolidated summary table contain inconsistencies. Re-run the notebook from beginning to end and reconcile the results before treating them as final.
- The analysis is exploratory; it is not a validated predictive model or an automated loan approval system.

</details>

<details>
<summary><strong>Data privacy</strong></summary>

Do not upload sensitive applicant-level or personally identifiable information to a public repository. Share raw data only through approved, access-controlled channels.

</details>

---

<div align="center">

**Consumer Lending Risk Insights Through Data-Driven Analytics**

Created by [Vaishnavi Paygude](https://github.com/VaishnaviPaygude96)

</div>
