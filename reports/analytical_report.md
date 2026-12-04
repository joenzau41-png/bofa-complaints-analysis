# Consumer Complaint Patterns and Response Trends: Bank of America (CFPB, 2017-2023)

**AnalystLab Africa | Experience Lab Internship Programme | Week 4 | Data Science track**
**Author:** [Your name]

> A complaint is an issue reported by a consumer. It does not by itself establish misconduct or prove a regulatory violation. Recorded company responses are labels in the dataset and are not evidence of satisfactory resolution.

---

## 1. Summary

This report analyses 62,516 consumer complaints recorded by the CFPB against Bank of America between 1 May 2017 and 28 August 2023. Complaint volume grew strongly after 2019, concentrated in checking or savings accounts and credit or prepaid cards. The recorded company response differs markedly by product, the share of complaints with a timely response fell in 2021 and has only partly recovered, and nearly four in five complaints are forwarded to the company by the CFPB on the day they are received. A sharp spike in July 2023 is traced to two products and a five-day burst, though the data cannot show why it occurred.

---

## 2. Scope and questions

The brief lists ten business questions. This report answers questions 1 to 8. Question 9 (forecasting) belongs to the Machine Learning track and question 10 (dashboard or AI assistant) to the Data Analytics and Generative AI tracks. The trend evidence in section 5 (RQ1) is relevant to forecasting.

Four research questions were tested:

| RQ | Question |
|---|---|
| 1 | Did monthly complaint volumes differ across years, and is there a trend? |
| 2 | Is the recorded company response category associated with product? |
| 3 | Do CFPB forwarding intervals differ across products? |
| 4 | Did the recorded timely-response rate change across years? |

---

## 3. Data and preparation

**Source.** CFPB consumer complaints (Bank of America), supplied by AnalystLab Africa: 62,516 records, 12 columns, one worksheet (`Data`) plus a data dictionary. The original file was preserved and all changes were made in code.

**Quality checks.** `Complaint ID` is unique (0 duplicates). Both date columns are valid dates covering 1 May 2017 to 28 August 2023, with no case of a complaint forwarded before it was received. No text column contained leading or trailing spaces.

**Handling of missing values.**

| Column | Missing | Treatment |
|---|---|---|
| Sub-product | 7 | "Not specified" (all 7 are Checking or savings account complaints with credit-reporting-style issues, hinting at possible product/issue mismatches) |
| Sub-issue | 10,858 (17.4%) | "Not specified"; the data dictionary says not all products have sub-issues |
| Company public response | 2,175 (3.5%) | "Pending (in progress)" for the 1,494 In-progress complaints; "Not recorded" for the other 681. 1,550 of the 2,175 blanks fall in 2023 |
| Timely response? | 1,494 (2.4%) | Kept blank, never converted to "No". All 1,494 are In progress and all are from 2023 |

**Derived fields.** `year`, `month`, `quarter`, `year_month`, `forwarding_days` (CFPB forwarding interval), `timely_status` and `timely_valid`.

**Categories.** "Referral" (10,766) and "Web Referral" (90) in Submitted via were kept separate because the data dictionary does not define them. Eight records have the response "Closed" without further detail and were also kept separate.

**Partial periods.** The dataset starts on 1 May 2017 and ends on 28 August 2023, so 2017 and 2023 each cover 8 months and August 2023 is incomplete. Yearly comparisons therefore use complaints per month.

---

## 4. Exploratory findings

### 4.1 Volume over time

| Year | Complaints | Months covered | Approx. per month |
|---|---|---|---|
| 2017 | 5,394 | 8 | 674 |
| 2018 | 7,872 | 12 | 656 |
| 2019 | 7,075 | 12 | 590 |
| 2020 | 8,942 | 12 | 745 |
| 2021 | 11,149 | 12 | 929 |
| 2022 | 12,953 | 12 | 1,079 |
| 2023 | 9,131 | 8 | 1,141 |

Monthly volume was fairly flat at 600 to 750 through early 2019, dipped to its lowest point in early 2019 (roughly 360), then climbed steadily. The 2023 average is lifted by July.

### 4.2 Products

| Product | Complaints | Share |
|---|---|---|
| Checking or savings account | 24,814 | 39.7% |
| Credit card or prepaid card | 16,197 | 25.9% |
| Credit reporting, credit repair, other personal consumer reports | 7,710 | 12.3% |
| Mortgage | 6,601 | 10.6% |
| Money transfer, virtual currency, or money service | 3,453 | 5.5% |
| Debt collection | 2,736 | 4.4% |
| Vehicle loan or lease | 633 | 1.0% |
| Payday, title, or personal loan | 333 | 0.5% |
| Student loan | 39 | 0.1% |

### 4.3 Issues

"Managing an account" is the most frequent issue (15,109; 24.2%), about three times the next one, "Incorrect information on your report" (4,931; 7.9%). The top ten issues cover about 66% of complaints. Because Issue values depend on Product (per the data dictionary), the issue ranking largely mirrors the product ranking.

### 4.4 Company responses

| Recorded response | Complaints | Share |
|---|---|---|
| Closed with explanation | 41,044 | 65.7% |
| Closed with monetary relief | 14,697 | 23.5% |
| Closed with non-monetary relief | 5,273 | 8.4% |
| In progress | 1,494 | 2.4% |
| Closed | 8 | 0.01% |

For public response, 96.5% of records (60,311) carry the same category, "chooses not to provide a public response". Only 30 records state a company position, so this field is not suitable for statistical testing.

### 4.5 Timely response

Across the 61,022 records with a valid Yes or No value, 96.06% are marked timely (58,619 Yes, 2,403 No). The 1,494 In-progress records are excluded and reported separately.

| Year | Yes | No | Timely rate |
|---|---|---|---|
| 2017 | 5,385 | 9 | 99.83% |
| 2018 | 7,860 | 12 | 99.85% |
| 2019 | 7,068 | 7 | 99.90% |
| 2020 | 8,880 | 62 | 99.31% |
| 2021 | 9,925 | 1,224 | 89.02% |
| 2022 | 12,386 | 567 | 95.62% |
| 2023 | 7,115 | 522 | 93.16% |

### 4.6 Forwarding interval

The interval from CFPB receipt to forwarding is heavily right-skewed. 79.4% of complaints were forwarded on the day received. Median 0 days, mean 1.22, 90th percentile 2 days, 95th percentile 5 days, 99th percentile 25 days, maximum 275. 435 complaints took more than 30 days. Mean intervals by product range from 0.74 days (credit reporting) to 1.86 days (mortgage), with student loan highest at 2.13 days on only 39 complaints. Every product has a median of 0.

### 4.7 The July 2023 spike

July 2023 recorded 1,749 complaints, the highest month in the data, compared with 1,018 in June (+731).

- **Products:** Checking or savings account rose from 423 to 883 (+460) and credit card from 281 to 483 (+202), together about 91% of the increase.
- **Issues:** the largest increases were "Managing an account" (229 to 425), "Opening an account" (61 to 183) and a funds-related issue (9 to 77).
- **Timing:** the five busiest days were consecutive (11 to 15 July: 183, 148, 108, 98 and 81 complaints), about 35% of the month's total.

The data show where and when the spike happened. They cannot show why.

---

## 5. Statistical analysis

All tests use a 5% significance level. Where p-values are extremely small they are reported as p < 0.001. Effect sizes are reported because very large samples make small differences statistically significant.

### RQ1: Monthly volume across years

- **H0:** monthly counts have the same distribution in every year. **H1:** at least one year differs.
- **Method:** Kruskal-Wallis (nonparametric), with the partial August 2023 excluded; Spearman correlation of month index against count for trend.
- **Result:** H = 57.57, p < 0.001; Spearman rho = 0.80, p < 0.001.
- **Interpretation:** volumes differ by year, with a strong upward trend, most clearly after early 2019.
- **Caveat:** consecutive months are not independent, so p-values are likely optimistic. Customer growth, product mix and filing channels are not controlled for.

### RQ2: Response category and product

- **H0:** response category is independent of product. **H1:** they are associated.
- **Method:** chi-square test of independence on the three final closed categories. Vehicle, payday and student loans were combined to satisfy the expected-count rule (smallest expected count 85.3). In-progress and the 8 "Closed" records were excluded.
- **Result:** chi-square = 5,426, df = 12, p < 0.001, Cramer's V = 0.21 (moderate).

| Product | Explanation | Monetary relief | Non-monetary relief |
|---|---|---|---|
| Checking or savings account | 61.5% | 33.3% | 5.1% |
| Credit card or prepaid card | 59.3% | 30.4% | 10.3% |
| Credit reporting | 80.7% | 3.6% | 15.7% |
| Debt collection | 88.1% | 4.1% | 7.8% |
| Money transfer | 80.1% | 18.7% | 1.2% |
| Mortgage | 75.2% | 11.4% | 13.4% |
| Other loans | 78.6% | 10.5% | 10.8% |

- **Interpretation:** the recorded response differs substantially by product. Monetary relief is far more common for checking and credit card complaints than for credit reporting and debt collection.
- **Caveat:** products involve different kinds of issues (a fee can be refunded, a disputed credit report entry usually cannot), so the difference may reflect issue mix rather than company behaviour. Association is not causation.

### RQ3: Forwarding interval and product

- **H0:** intervals have the same distribution across products. **H1:** at least one product differs.
- **Method:** Kruskal-Wallis, chosen because 79% of intervals are zero.
- **Result:** H = 1,527, p < 0.001, eta-squared = 0.024.
- **Interpretation:** the difference is statistically significant but the effect is small. It comes from the tail of late forwards, not from typical complaints.
- **Caveat:** the interval is CFPB processing time and says nothing about company response speed.

### RQ4: Timely rate across years

- **H0:** timely rate is the same in every year. **H1:** it differs.
- **Method:** chi-square on year by Yes/No (In-progress excluded; smallest expected count 212.4).
- **Result:** chi-square = 2,662, df = 6, p < 0.001, Cramer's V = 0.21.
- **Interpretation:** the rate fell sharply in 2021 (89.0%). That year holds 1,224 of the 2,403 "No" values (about 51%). The rate remained below its pre-2020 level in 2022 and 2023.
- **Caveat:** the data give no reason for the fall. Higher volume, operational changes or recording changes are untested hypotheses. The 2023 figure excludes in-progress complaints that may still change.

---

## 6. Supported findings

1. Complaint volume rose strongly after 2019 (RQ1).
2. Checking or savings accounts and credit or prepaid cards account for about two thirds of complaints, and "Managing an account" is the leading issue.
3. The recorded response category varies by product, with monetary relief concentrated in checking and credit card complaints (RQ2).
4. The recorded timely-response rate dropped to 89.0% in 2021 and has not returned to its earlier 99%+ level (RQ4).
5. Most complaints are forwarded the same day; product differences in forwarding time are significant but small (RQ3).
6. The July 2023 spike was concentrated in two products and a five-day burst.

---

## 7. Recommendations

1. **Monitor timeliness by year and by product.** The 2021 fall is the clearest deviation in the data, and a routine view would show similar shifts early.
2. **Investigate the 2021 timeliness dip and the July 2023 spike using additional sources**, such as complaint narratives or internal operational records. These records show when the events happened but not why.
3. **Report medians with means for forwarding intervals.** With 79% of complaints forwarded the same day, the mean (1.22 days) is driven by a small number of long delays, and tracking the 95th percentile and complaints over 30 days gives a clearer picture.

---

## 8. Limitations and alternative explanations

- **No narratives.** Without complaint text, causes and complaint quality cannot be assessed. Sentiment analysis is out of scope.
- **Counts are not performance.** Complaint volume depends on customer numbers, awareness of the CFPB channel and consumer behaviour as well as on company conduct. Rising volume may reflect a larger customer base or easier filing.
- **Responses are labels.** "Closed with explanation" does not show the company was right, and "Closed with monetary relief" does not show the consumer was satisfied.
- **Forwarding interval is not company time.** It measures CFPB processing only.
- **Partial periods.** 2017, 2023 and especially August 2023 are incomplete, so yearly totals are not directly comparable.
- **Dependence in time.** Monthly counts are autocorrelated, which weakens the RQ1 p-values.
- **Small groups.** Student loan (39 records) and the 8 "Closed" records support no reliable statistics. Public response (96.5% one category) was not tested.
- **Multiple tests.** Four tests were run, so individual p-values should be read together with effect sizes and the descriptive tables.
- **Unexplained categories.** "Referral" versus "Web Referral" is undefined in the data dictionary.

---

## 9. Reproducibility

Notebooks 01 to 04 in `notebooks/` reproduce every number in this report from `data/raw/` using the environment in `requirements.txt` (setup in `README.md`). Cleaning decisions are logged in `reports/data_quality_log.md`.

![Recorded timely-response rate by year](figures/timely_rate_by_year.png)

---

*Source: Consumer Financial Protection Bureau (CFPB) complaint data, supplied by AnalystLab Africa. This is an independent learning project, not an official CFPB or Bank of America product.*
