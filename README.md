# Female Breast Cancer Burden in South Asia (2000 vs. 2023)

A comparative health economics analysis quantifying the burden of female breast cancer across eight South Asian nations (**India, Pakistan, Bangladesh, Nepal, Sri Lanka, Bhutan, Maldives, and Afghanistan**) using the **Disability-Adjusted Life Years (DALY)** framework and **IHME Global Burden of Disease (GBD) 2023** estimates.

## Key Findings (Ages 25–95+, 2000 vs. 2023)

* **Nearly 3x Regional Burden Growth:** Total regional DALYs rose from **1,628,104** in 2000 to **4,817,860** in 2023 (**+3,189,756**; **+195.9%**).
* **Demographic Concentration:** India, Pakistan, and Bangladesh accounted for **96.5%** of regional DALYs in 2000 and **96.8%** in 2023. India alone contributed **66.5%** of the total regional increase (+2,122,092 DALYs).
* **Driven by Premature Mortality:** Years of Life Lost (**YLLs**) account for **94.0%–97.5%** of total DALYs across all eight countries in both years.
* **Rising Survival / Disability Share:** Regional prevalence grew **+275.4%** (574,658 to 2,157,034), outpacing deaths at **+216.0%** (44,980 to 142,149). Consequently, YLD share rose in every country, reaching **6.0%** in Sri Lanka and the Maldives.
* **Prime-Age Impact:** Peak burden falls in middle adulthood (ages 35–59), shifting to older age brackets in five countries (India, Bangladesh, Nepal, Sri Lanka, Maldives) while shifting younger in Bhutan (45–49 to 35–39). Regionally, **45.0%** of all DALYs in 2023 occurred before age 50 (down from 50.0% in 2000).

## Country-Level Summary

| Country | DALYs (2000) | DALYs (2023) | Absolute Change | % Change | Peak Age (2000 → 2023) | YLD Share (2000 → 2023) |
|---|---:|---:|---:|---:|:---:|:---:|
| **India** | 1,138,442 | 3,260,534 | +2,122,092 | +186.4% | 45–49 → 50–54 | 2.8% → 3.5% |
| **Pakistan** | 282,531 | 926,608 | +644,078 | +228.0% | 45–49 → 45–49 | 2.7% → 3.0% |
| **Bangladesh** | 150,625 | 477,316 | +326,691 | +216.9% | 40–44 → 50–54 | 2.8% → 3.7% |
| **Sri Lanka** | 30,779 | 83,242 | +52,463 | +170.4% | 50–54 → 55–59 | 4.0% → 6.0% |
| **Nepal** | 19,103 | 47,716 | +28,613 | +149.8% | 45–49 → 50–54 | 2.7% → 3.3% |
| **Afghanistan** | 5,517 | 19,704 | +14,187 | +257.2% | 50–54 → 50–54 | 2.6% → 2.9% |
| **Bhutan** | 817 | 2,160 | +1,343 | +164.5% | 45–49 → 35–39 | 2.5% → 3.2% |
| **Maldives** | 290 | 579 | +288 | +99.4% | 40–44 → 55–59 | 3.6% → 6.0% |
| **South Asia Total** | **1,628,104** | **4,817,860** | **+3,189,756** | **+195.9%** | — | **2.8% → 3.5%** |

## Data & Methodology

* **Source:** IHME Global Burden of Disease Study 2023 (GBD 2023 Results Tool).
* **Sample:** 2,400 filtered observations (`8 countries × 2 years × 5 measures × 2 metrics × 15 age groups`), excluding ages 20–24 (160 rows).
* **Validation:** All 240 age-specific rows and 16 country-year totals pass the accounting identity check $|\text{DALYs} - (\text{YLLs} + \text{YLDs})| < 0.001$ (maximum observed discrepancy: $9.3 \times 10^{-10}$).
* **Scope & Limitations:** Two-point descriptive comparison using absolute counts (`Number` metric); reflects both demographic shifts (population growth and aging) and underlying epidemiological changes. Age-specific rates are preserved separately in the workbook without summing across brackets.

## Repository Contents

* [`model/GBD_Breast_Cancer_DALY_Model.xlsx`](model/GBD_Breast_Cancer_DALY_Model.xlsx) — 19-sheet live-formula workbook containing filtered GBD data, accounting checks, confidence intervals, peak-age verification, age-specific rates, and chart data.
* [`docs/South_Asia_Breast_Cancer_DALY_Report.pdf`](docs/South_Asia_Breast_Cancer_DALY_Report.pdf) — Full analytical report.
* [`docs/South_Asia_Breast_Cancer_Presentation.pdf`](docs/South_Asia_Breast_Cancer_Presentation.pdf) — Summary presentation deck.

## Authors

Abhishek Nagora, Hargun Kaur, and Rishav Jha — *MPE 154: Economics of Health and Environment*.
