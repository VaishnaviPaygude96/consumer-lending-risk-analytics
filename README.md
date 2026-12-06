<div align="center">

<h1>CONSUMER LENDING RISK INSIGHTS</h1>
<p><strong>From applicant and loan-history data to decision-ready credit-risk insights.</strong></p>
<p>A reproducible exploratory data analysis and statistical testing project to understand applicant profiles, previous loan behaviour and patterns associated with repayment difficulties.</p>



<p>
  <a href="#executive-overview">Overview</a> ·
  <a href="#key-analysis-areas">Analysis</a> ·
  <a href="#key-findings">Findings</a> ·
  <a href="#pipeline">Workflow</a> ·
  <a href="#quick-start">Quick start</a> ·
  <a href="#methodology-and-guardrails">Methodology</a>
</p>

</div>

---

## Executive overview

Consumer lending institutions need to assess repayment risk while maintaining responsible and fair lending practices. This project explores applicant information and previous loan application history to understand patterns associated with payment difficulties.

The work combines data understanding, cleaning, exploratory data analysis, visual investigation and statistical hypothesis testing. The goal is to translate the analysis into clear business observations and cautious recommendations.

<table>
  <tr>
    <td width="25%" align="center">
      <h2>3</h2>
      <sub>DATA SOURCES</sub>
    </td>
    <td width="25%" align="center">
      <h2>2</h2>
      <sub>APPLICANT OUTCOMES</sub>
    </td>
    <td width="25%" align="center">
      <h2>5</h2>
      <sub>HYPOTHESIS QUESTIONS</sub>
    </td>
    <td width="25%" align="center">
      <h2>EDA</h2>
      <sub>ANALYTICAL FOCUS</sub>
    </td>
  </tr>
</table>

<p align="center">
  <sub>Applicant profile · Previous loan history · Statistical testing · Business interpretation</sub>
</p>

> **Target definition:** `TARGET = 1` represents applicants with payment difficulties (defaulted or significantly delayed), while `TARGET = 0` represents applicants who repaid on time.

## Project objectives

- Understand the structure, quality and meaning of the applicant and previous-loan datasets.
- Identify missing values, duplicates, unusual values and data-quality issues.
- Explore applicant characteristics such as income, age, education, employment and credit amount.
- Compare defaulters and non-defaulters across financial, demographic and behavioural attributes.
- Examine previous loan application history, including refused and approved contracts.
- Apply appropriate statistical tests to selected business questions.
- Convert analytical observations into practical recommendations while recognizing fairness and data limitations.

## Key analysis areas <a id="key-analysis-areas"></a>

<table>
  <tr>
    <td width="33%" valign="top">
      <h3>Data understanding</h3>
      <ul>
        <li>Dataset dimensions and schema</li>
        <li>Data types and variable meanings</li>
        <li>Missing-value assessment</li>
        <li>Duplicate and anomaly checks</li>
        <li>Cleaning decisions</li>
      </ul>
    </td>
    <td width="33%" valign="top">
      <h3>Exploratory analysis</h3>
      <ul>
        <li>Applicant financial profile</li>
        <li>Demographic comparisons</li>
        <li>Previous loan behaviour</li>
        <li>Default-rate comparisons</li>
        <li>Correlation and multivariate analysis</li>
      </ul>
    </td>
    <td width="33%" valign="top">
      <h3>Statistical analysis</h3>
      <ul>
        <li>Two-sample mean comparison</li>
        <li>Two-proportion comparison</li>
        <li>Chi-square association test</li>
        <li>One-proportion benchmark test</li>
        <li>Business interpretation</li>
      </ul>
    </td>
  </tr>
</table>

## Datasets

The project uses three source files:

| Dataset | Description |
|---|---|
| `credit_risk_applicants.csv` | Current applicant details, financial attributes, external credit scores and target outcome |
| `credit_risk_previous_loans.csv` | Previous loan applications and contract details, connected to applicants through `SK_ID_CURR` |
| `credit_risk_metadata.csv` | Data dictionary containing variable descriptions |

### Important fields

| Field | Meaning |
|---|---|
| `SK_ID_CURR` | Applicant identifier used to connect current and previous loan records |
| `TARGET` | Current repayment outcome: 1 = payment difficulties, 0 = repaid on time |
| `NAME_CONTRACT_STATUS` | Status of a previous loan application, such as Approved, Refused, Cancelled or Unused Offer |
| `AMT_INCOME_TOTAL` | Applicant's total income |
| `AMT_CREDIT` | Credit amount of the current application |
| `AMT_ANNUITY` | Loan annuity amount |
| `DAYS_EMPLOYED` | Employment duration represented in days |
| `EXT_SOURCE_1`, `EXT_SOURCE_2`, `EXT_SOURCE_3` | External score variables |

The exact field definitions should be interpreted using the supplied metadata file.

## Key findings <a id="key-findings"></a>

The analysis investigates the following patterns:

| Business area | Observation from the analysis |
|---|---|
| Applicant income | Compares income distributions between applicants with and without payment difficulties |
| Gender | Examines whether observed default proportions differ between gender groups |
| Education | Tests whether education category and repayment outcome are associated |
| Previous rejection | Compares current default rates for applicants with and without a previous refused application |
| External scores | Explores how external score distributions differ across repayment outcomes |
| Credit and income | Examines the relationship between applicant income, requested credit and target outcome |

### Previous rejection analysis

Previous application records are linked to current applicants using `SK_ID_CURR`. An indicator is created to identify whether an applicant has at least one previous application with `NAME_CONTRACT_STATUS = 'Refused'`.

The analysis then compares current default proportions between the two groups. A previous refusal is treated as a possible risk signal for investigation, not as proof that an applicant will default.

> **Interpretation guardrail:** Differences and statistical associations do not establish causation. They should not be converted directly into automatic lending decisions.

## Hypothesis testing

Five business questions are evaluated in the notebook.

| # | Business question | Statistical method |
|---:|---|---|
| 1 | Do applicants with payment difficulties have a different average income from applicants who repaid on time? | Two-sample Z-test for means, as implemented in the notebook |
| 2 | Does the default proportion differ between gender groups? | Two-proportion Z-test |
| 3 | Is education level associated with repayment outcome? | Chi-square test of independence |
| 4 | Do applicants with a previous loan rejection have a different current default proportion? | Two-proportion Z-test |
| 5 | Is the observed company default proportion higher than a selected reference benchmark? | One-proportion Z-test |

For each test, the notebook documents the hypotheses, selected test, test statistic, p-value and interpretation. Assumptions and the suitability of the benchmark should be reviewed before final reporting.

> **Benchmark caution:** The project notebook uses a 1.1% reference value for the company-versus-industry comparison. The project problem statement does not provide this benchmark. A reliable source and like-for-like comparison of population, product, period and default definition are required before drawing an industry-level conclusion.

## Business recommendations

1. **Use a broader risk assessment:** consider income, requested credit, repayment obligations and validated credit indicators together rather than relying on a single variable.
2. **Treat previous rejection as supporting information:** investigate prior application history as one signal, not as an automatic rejection rule.
3. **Monitor portfolio segments:** track default patterns over time and investigate material changes across relevant applicant and loan segments.
4. **Validate affordability:** assess the relationship between income, credit amount and repayment obligations.
5. **Review fairness:** assess policy outcomes for unintended bias. Demographic characteristics should not be used as standalone adverse decision criteria.
6. **Validate before implementation:** confirm findings on representative, current data before changing lending policy.

## Pipeline <a id="pipeline"></a>

The analytical workflow follows this sequence:

<p align="center">
  <strong>LOAD DATA</strong> → <strong>UNDERSTAND</strong> → <strong>CLEAN</strong> → <strong>EXPLORE</strong> → <strong>COMPARE</strong> → <strong>TEST HYPOTHESES</strong> → <strong>INTERPRET</strong> → <strong>RECOMMEND</strong>
</p>

| Stage | Activities | Output |
|---|---|---|
| 01 · Data loading | Load applicant, previous-loan and metadata files | DataFrames ready for analysis |
| 02 · Data understanding | Inspect shape, columns, data types and variable definitions | Initial data profile |
| 03 · Data cleaning | Assess missing values, duplicates, anomalies and cleaning requirements | Cleaned analysis datasets |
| 04 · Univariate analysis | Explore individual numerical and categorical variables | Distribution summaries |
| 05 · Bivariate analysis | Compare target outcomes across applicant and loan attributes | Segment-level comparisons |
| 06 · Multivariate analysis | Explore combined relationships among financial and applicant variables | Multivariable observations |
| 07 · Hypothesis testing | Conduct the five selected statistical tests | Test statistics and p-values |
| 08 · Business interpretation | Explain findings, limitations and potential actions | Recommendations and conclusion |

## Quick start <a id="quick-start"></a>

### 1. Clone the repository

```bash
git clone https://github.com/VaishnaviPaygude96/consumer-lending-risk-analytics.git
cd consumer-lending-risk-analytics
```

### 2. Create a virtual environment

```bash
python -m venv .venv
```

**Windows PowerShell**

```powershell
.venv\Scripts\Activate.ps1
```

**macOS / Linux**

```bash
source .venv/bin/activate
```

### 3. Install dependencies

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

### 4. Add the datasets

Place the three CSV files in the location expected by the notebook. The notebook's original Google Colab paths use:

```text
/content/sample_data/credit_risk_applicants.csv
/content/sample_data/credit_risk_previous_loans.csv
/content/sample_data/credit_risk_metadata.csv
```

If running locally, update the file paths in the notebook to match your local dataset directory.

### 5. Open Jupyter Notebook

```bash
jupyter notebook
```

Open the project notebook and execute the cells in order.

## Deliverables

| Artifact | Purpose |
|---|---|
| Jupyter Notebook | Data cleaning, EDA, statistical testing and business interpretation |
| `README.md` | Project overview, workflow, setup and methodology |
| `requirements.txt` | Python package dependencies |
| Project report PDF | Summary of the analysis, findings and recommendations |

## Technology



- **Programming:** Python
- **Data manipulation:** Pandas, NumPy
- **Visualization:** Matplotlib, Seaborn
- **Statistical analysis:** SciPy, Statsmodels
- **Environment:** Jupyter Notebook

## Methodology and guardrails <a id="methodology-and-guardrails"></a>

This project distinguishes descriptive patterns, statistical associations and business recommendations. The analysis does not establish causality or validate a production credit-risk model.

<details>
<summary><strong>Data and analysis considerations</strong></summary>

- Applicant and previous-loan data are connected through `SK_ID_CURR`.
- Previous rejection is identified from historical records with `NAME_CONTRACT_STATUS = 'Refused'`.
- `TARGET = 1` is the payment-difficulty class; `TARGET = 0` is the on-time repayment class.
- Missing values and unusual values should be interpreted according to variable meaning and the documented cleaning steps.
- Statistical significance should be considered alongside effect size, sample composition and practical business importance.
- A p-value does not measure the size or business importance of an effect.

</details>

<details>
<summary><strong>Limitations and reproducibility notes</strong></summary>

- The notebook's saved individual hypothesis-test outputs and its consolidated summary table contain inconsistencies. Re-run the notebook from the first cell and reconcile the reported statistics and interpretations before using them as final results.
- The notebook has not been independently executed end-to-end as part of preparing this README.
- The 1.1% industry benchmark needs a reliable source and a comparable default definition.
- The findings describe the analyzed dataset and should not be assumed to generalize to all lending populations.
- This project does not currently include a validated predictive model, model deployment or automated loan approval system.
- Raw applicant-level data should only be shared through approved, access-controlled channels.

</details>

## Repository map

```text
consumer-lending-risk-analytics/
│
├── Consumer_Lending_Risk_Insights_Problem_Statement_Aligned.ipynb
├── README.md
├── requirements.txt
└── Consumer_Lending_Risk_Insights_Report.pdf
```

*Update the repository map if your final GitHub file names or folder structure differ.*

## Data privacy

Applicant-level financial information can be sensitive. Do not commit raw datasets, personally identifiable information or restricted records to a public repository. Share data only through approved, access-controlled channels.

---

<div align="center">
  <p><strong>Built as a data analytics project — from data understanding to responsible business insights.</strong></p>
  <sub>Consumer Lending Risk Insights Through Data-Driven Analytics</sub><br>
  <sub>Maintained by <a href="https://github.com/VaishnaviPaygude96">@VaishnaviPaygude96</a></sub>
</div>
