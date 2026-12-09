# Bank of America Consumer Complaint Analysis (CFPB, 2017-2023)

Exploratory data analysis and statistical testing of 62,516 consumer complaints recorded by the Consumer Financial Protection Bureau (CFPB) against Bank of America.

**Programme:** AnalystLab Africa, Experience Lab Internship Programme, Week 4
**Track:** Data Science
**Project:** Consumer Complaint Trends and Response Intelligence Platform
**Author:** Joel Nzau Kaloki

> **Responsible-use note.** A complaint is an issue reported by a consumer. It does not by itself establish misconduct or prove that the company broke any regulation. Recorded company responses are labels in the dataset, not proof that a complaint was resolved to the consumer's satisfaction.

---

## 1. Project overview

The aim is to understand complaint volumes, the products and issues complaints involve, how companies' responses were recorded, and how long the CFPB took to forward complaints to the company. This repository covers the Data Science track: data preparation, exploratory analysis, hypothesis testing, interpretation and limitations.

### Business questions covered

| # | Question | Where answered |
|---|---|---|
| 1 | How did complaint volumes change, 2017 to 2023? | Notebook 03, 04 (RQ1) |
| 2 | Which products have the most complaints? | Notebook 03 |
| 3 | What are the most frequently reported issues? | Notebook 03 |
| 4 | How do issues differ across products? | Notebook 03 and report (Issue values depend on Product) |
| 5 | How long between CFPB receipt and forwarding to the company? | Notebook 03, 04 (RQ3) |
| 6 | Which company response categories are most common? | Notebook 03, 04 (RQ2) |
| 7 | What percentage has a recorded timely response? | Notebook 03, 04 (RQ4) |
| 8 | Have patterns and responses changed over time? | Notebook 03, 04 (RQ1, RQ4) |
| 9 | Can history support complaint-volume forecasting? | Outside this track (Machine Learning track). Trend evidence is in RQ1 |
| 10 | Dashboard or AI assistant access | Outside this track (Data Analytics and Generative AI tracks) |

---

## 2. Data

| Item | Detail |
|---|---|
| Source | Consumer Financial Protection Bureau (CFPB), via AnalystLab Africa |
| Files | `Consumer_Complaints.xlsx` (sheet `Data`), `ConsumerComplaints_DataDictionary.csv` |
| Records | 62,516 complaints, 12 columns |
| Period | 1 May 2017 to 28 August 2023 |
| Primary key | `Complaint ID` (62,516 unique values, 0 duplicates) |

The original files are never modified. All cleaning happens in code and the cleaned output is written to `data/processed/`.

### Key definitions

- **Date submitted:** the date the CFPB received the complaint.
- **Date received:** the date the CFPB sent the complaint to the company.
- **Forwarding interval:** `Date received - Date submitted`, in days. This is CFPB processing time, **not** the company's response or resolution time.
- **Timely response rate:** share of complaints marked `Yes`, calculated only over records with a valid `Yes` or `No` value. Blank values (all "In progress") are excluded and reported separately.
- **Partial periods:** May to December 2017 (8 months) and January to August 2023 (8 months, with August ending on the 28th) are partial years. Yearly totals are compared using complaints per month.

---

## 3. Repository structure

```
bofa-complaints-analysis/
├── data/
│   ├── raw/                  <- original files (never edited)
│   └── processed/            <- cleaned dataset written by notebook 02
├── notebooks/
│   ├── 01_data_inspection.ipynb
│   ├── 02_data_cleaning.ipynb
│   ├── 03_exploratory_analysis.ipynb
│   └── 04_statistical_tests.ipynb
├── reports/
│   ├── analytical_report.md
│   ├── data_quality_log.md
│   └── figures/
├── README.md
└── requirements.txt
```

---

## 4. Setup and reproduction

Requires Python 3.10 or later (developed with Python 3.14 and pandas 3.1).

```bash
git clone https://github.com/joenzau41-png/bofa-complaints-analysis
cd bofa-complaints-analysis

python -m venv .venv
# Windows (PowerShell):  .venv\Scripts\Activate.ps1
# Mac/Linux:             source .venv/bin/activate

pip install -r requirements.txt
```

Place `Consumer_Complaints.xlsx` and `ConsumerComplaints_DataDictionary.csv` in `data/raw/` if they are not already there.

Run the notebooks **in order** (each reads files created by the one before):

| Notebook | Purpose | Output |
|---|---|---|
| `01_data_inspection.ipynb` | Structure, missing values, dates, categories | Findings logged in `reports/data_quality_log.md` |
| `02_data_cleaning.ipynb` | Documented cleaning and derived fields | `data/processed/consumer_complaints_clean.csv` |
| `03_exploratory_analysis.ipynb` | Trends, products, issues, responses, intervals | Tables and charts |
| `04_statistical_tests.ipynb` | Four research questions with tests | Test results and interpretation |

---

## 5. Methodology

**Preparation (notebooks 01 and 02).** Inspected shape, types, key uniqueness, missing values, date validity and category values. Missing values were handled according to what they mean (see section 6). Derived fields: `year`, `month`, `quarter`, `year_month`, `forwarding_days`, `timely_status`, `timely_valid`.

**Exploration (notebook 03).** Annual and monthly volumes, product and issue distributions, response categories, timely rate by year, forwarding intervals by product, and an investigation of the July 2023 spike.

**Statistical testing (notebook 04).**

| RQ | Question | Test | Why this test |
|---|---|---|---|
| 1 | Do monthly volumes differ across years? Is there a trend? | Kruskal-Wallis; Spearman correlation | Monthly counts are not assumed normal |
| 2 | Is the response category associated with product? | Chi-square, Cramer's V | Two categorical variables; expected counts checked (smallest 85.3) |
| 3 | Do forwarding intervals differ across products? | Kruskal-Wallis, eta-squared | Intervals are heavily skewed (79% are zero) |
| 4 | Did the timely rate change across years? | Chi-square, Cramer's V | Two categorical variables; smallest expected count 212.4 |

Effect sizes are reported alongside p-values because with more than 60,000 records almost any difference is statistically significant.

---

## 6. Data-quality decisions (summary)

Full detail is in [`reports/data_quality_log.md`](reports/data_quality_log.md).

| Column | Issue | Decision |
|---|---|---|
| Sub-product | 7 blank | Filled with "Not specified" (all 7 are Checking or savings account) |
| Sub-issue | 10,858 blank (17.4%) | Filled with "Not specified"; many issues have no sub-issue |
| Company public response | 2,175 blank | "Pending (in progress)" for 1,494 In-progress complaints; "Not recorded" for the other 681 |
| Timely response? | 1,494 blank | Left blank; all are "In progress". Never treated as "No". New column `timely_status` |
| Submitted via | "Referral" and "Web Referral" | Kept separate; the data dictionary does not define them |
| Company response to consumer | 8 records labelled only "Closed" | Kept as a separate category |

---

## 7. Key findings

1. **Volume rose strongly after 2019.** Complaints per month were roughly 590 in 2019 and roughly 1,080 in 2022 (Spearman rho = 0.80, p < 0.001).
2. **Two products dominate.** Checking or savings accounts (39.7%) and credit or prepaid cards (25.9%) make up about two thirds of complaints. "Managing an account" is the top issue (24.2%).
3. **Response categories differ by product.** "Closed with monetary relief" is recorded for about 33% of checking and 30% of credit card complaints, versus under 5% for credit reporting and debt collection (Cramer's V = 0.21).
4. **The recorded timely rate dipped in 2021.** It was above 99% in 2017-2020, 89.0% in 2021, 95.6% in 2022 and 93.2% in 2023 (overall 96.06% across 61,022 valid records).
5. **Most complaints are forwarded the same day.** Median 0 days, 95th percentile 5 days, 435 complaints over 30 days (maximum 275). Product differences are statistically significant but small (eta-squared = 0.024).
6. **July 2023 was the busiest month** (1,749 complaints, up from 1,018 in June). Checking and credit card complaints accounted for about 91% of the increase, and 11 to 15 July alone held about 35% of the month's complaints. The dataset cannot explain why.

See [`reports/analytical_report.md`](reports/analytical_report.md) for the full write-up.

---

## 8. Assumptions and limitations

- The dataset contains no complaint narratives, so causes cannot be established, and sentiment or narrative analysis is out of scope.
- Complaint counts reflect consumer reporting behaviour and the CFPB process, not necessarily underlying company performance. Changes in customer numbers or complaint channels are not controlled for.
- The forwarding interval is CFPB processing time, not company response time.
- Partial first and last periods require per-month comparisons; August 2023 is incomplete.
- 96.5% of public responses are the same category, and only 30 records carry a stated company position, so public response is not suitable for statistical testing.
- Monthly observations are autocorrelated, so p-values from RQ1 are likely optimistic.
- Small categories (for example Student loan, 39 records) give unstable statistics.

---

## 9. Contribution and collaboration

**My role.** I completed the Data Science track individually: data inspection and
cleaning, exploratory analysis, hypothesis testing, interpretation and the written
report. All code, documentation and findings in this repository are my own work.

**What I produced.**
- A cleaned, reproducible dataset (`data/processed/consumer_complaints_clean.csv`)
  built by `02_data_cleaning.ipynb` from the untouched raw file.
- A data-quality log documenting every cleaning decision and the reasoning behind it.
- Four research questions tested with appropriate statistical methods, with effect
  sizes and stated limitations.
- An analytical report and a README so that a reviewer can reproduce the results.

**How my work supports the other tracks.**
- *Data Analytics (dashboard):* the cleaned dataset, the added year, month, quarter and
  forwarding-interval fields, and the KPI definitions used here (timely rate calculated
  only over Yes/No records with In-progress reported separately; forwarding interval as
  CFPB processing time) can be reused so dashboard figures match mine.
  Verified benchmarks: 62,516 complaints, 96.06% timely rate, mean forwarding interval
  1.22 days.
- *Machine Learning (forecasting):* the monthly trend analysis shows that 2017 and 2023
  are partial years and August 2023 is a partial month, that the series dips in early
  2019 and rises afterwards, and that July 2023 is an unusual spike. These need to be
  handled when building forecasts.
- *Generative AI (assistant):* the data dictionary findings, KPI definitions and
  documented limitations (no narratives, responses are labels not outcomes) can be used
  as grounding and as a source of validated answers for testing the assistant.
- *Project Management:* the data-quality log gives concrete evidence for the risk
  register items on incomplete records, date calculations and misinterpretation of
  company responses.

**Collaboration evidence.** [Describe what actually happened: for example, which
teammates you shared the cleaned dataset or definitions with, how you agreed on shared
definitions, any meetings or messages. If you did not collaborate directly, say so
plainly rather than overstating it.]

**Revisions.** During the analysis I changed my approach as the evidence required:
- I split the blank "Company public response" label into "Pending (in progress)" and
  "Not recorded" after finding that 1,550 of the 2,175 blanks fall in 2023 and that
  all 1,494 In-progress complaints are from 2023.
- I compared years by complaints per month after finding that 2017 and 2023 are partial
  years.
- I grouped small loan products before the chi-square test so the expected-count
  assumption was met.
- [Add any revisions you made after mentor or peer feedback, with the date and what
  changed.]
---

## 10. Source and attribution

Dataset: *Consumer Complaints on Financial Products and Services, Bank of America (2017-2023)*, provided by the Consumer Financial Protection Bureau (CFPB) and supplied by AnalystLab Africa. This project is an independent learning exercise and is not an official CFPB or Bank of America product.

#AnalystLabAfrica
