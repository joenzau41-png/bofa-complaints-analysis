# Data Quality Log

Dataset: Consumer_Complaints.xlsx (CFPB complaints, Bank of America, 2017-2023)
Original file preserved in `data/raw/` and never modified.

## 1. Structure checks
| Check | Result |
|---|---|
| Rows x columns | 62,516 x 12 (matches assignment) |
| Complaint ID unique | Yes, 62,516 unique, 0 duplicates |
| Date columns | Already stored as dates |
| Date range | 2017-05-01 to 2023-08-28 |
| Negative forwarding intervals | 0 |
| Leading/trailing spaces in text columns | 0 |

## 2. Missing values and decisions
| Column | Missing | % | Decision | Reason |
|---|---|---|---|---|
| Sub-product | 7 | 0.01 | Filled with "Not specified" | Scattered gaps, no pattern |
| Sub-issue | 10,858 | 17.37 | Filled with "Not specified" | Many issues have no sub-issue |
| Company public response | 2,175 | 3.48 | Split by meaning: "Pending (in progress)" (1,494) and "Not recorded" (681) | All 1,494 In-progress complaints are from 2023. The 681 blanks in closed complaints (Closed 8; with explanation 469; with monetary relief 164; with non-monetary relief 40) have no documented reason |
| Timely response? | 1,494 | 2.39 | Left blank; new column `timely_status` | All 1,494 are "In progress" (verified). Not treated as "No" |

## 3. Category observations
- Company response to consumer has 5 values. "Closed" (8 records) is distinct from the other "Closed with..." values and was kept separate.
- Submitted via: the data dictionary gives no definitions for individual channels. "Referral" (10,766) and "Web Referral" (90) are kept as separate categories because merging them would be an unsupported assumption.
- Per the data dictionary, Issue values depend on Product, so product-by-issue comparisons contain structurally impossible combinations.

## 4. Derived fields
year, month, quarter, year_month (from Date submitted); forwarding_days = Date received - Date submitted (CFPB forwarding interval, not company response time); timely_status; timely_valid.

## 5. Interpretation notes
- A complaint is a consumer-reported issue, not proof of misconduct.
- Recorded company responses do not prove satisfactory resolution.
- Forwarding interval: median 0 days, mean 1.22, max 275 (right-skewed).
- August 2023 ends on the 28th (partial month).