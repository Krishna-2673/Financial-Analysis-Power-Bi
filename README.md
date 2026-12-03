# Financial Loan Analysis Dashboard (Power BI)

An interactive Power BI reporting solution designed to evaluate loan application volume, funded and received amounts, interest rates, debt-to-income (DTI) trends, borrower demographics, and **Good vs. Bad Loan** performance.

## Dashboard Pages

- **Home:** Title screen with quick navigation to **Summary**, **Overview**, and **Detail** views.
- **Summary:** Compares **Good Loan** vs. **Bad Loan** performance across loan applications, funded amounts, received amounts, installments, total accounts, and total payments, alongside a breakdown by `Loan_status` (*Fully Paid*, *Charged Off*, *Current*).
- **Overview:** Displays loan applications by employee length, monthly total received amount trends, and breakdowns by loan term (*36 months* vs. *60 months*), home ownership (*MORTGAGE*, *RENT*, *OWN*), and verification status.
- **Detail:** Provides a granular loan-level table with dynamic filtering by **State**, **Grade**, and **Good vs Bad Loan**.

## Key & Custom Measures

- **Portfolio & Time Intelligence:** `Total Loan Applications`, `Total Funded Amount`, `Total Received amount`, `Avg Interest Rate`, `Avg Dti`, plus **MTD** and **PMTD** equivalents.
- **Risk Segmentation:** `Good vs Bad`, `Good Loan Applications`, `Good Loan Funded Amount`, `Good loan Received Amount`, `Good Loan %`, `Bad Loan Applications`, `Bad Loan Funded Amount`, `Bad Loan Received Amount`, and `Bad Loan %`.

## Dashboard Preview

| Home | Summary |
| :---: | :---: |
| ![Home View](images/01_home.png) | ![Summary View](images/02_summary.png) |

| Overview | Detail |
| :---: | :---: |
| ![Overview View](images/03_overview.png) | ![Detail View](images/04_detail.png) |

