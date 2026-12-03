# Financial Loan Analysis Report

An interactive Power BI report analyzing loan application volume, funded and received amounts, borrower credit and employment profiles, interest rates, debt-to-income (DTI) ratios, and loan performance across a 4-page layout.

## Executive Summary & Headline KPIs

Across the full unfiltered view, the report tracks:

* **Total Loan Applications:** 26.27bn overall (3.44bn MTD vs. 3.17bn PMTD)
* **Total Funded Amount:** $435.76M overall ($54M MTD vs. $48M PMTD)
* **Total Received Amount:** $473M overall ($58M MTD vs. $50M PMTD)
* **Avg Interest Rate:** 12.05% overall (12% MTD vs. 11.9% PMTD)
* **Avg DTI:** 13.33% overall (13.7% MTD vs. 13.3% PMTD)

## Report Structure & Pages

The left navigation panel provides page switching (`Home`, `Summary`, `Overview`, `Detail`) alongside global filter slicers on the analytical views for **State**, **Grade**, and **Good Vs Bad Loan**.

### 1. Home (`FINANCIAL ANALYSIS REPORT`)
Landing screen featuring title branding, a financial growth visual, and navigation buttons to jump directly into `Summary`, `Overview`, or `Detail`.

![Home Page](home.jpg)
* **Navigation:** Quick-access buttons for `Home`, `Summary`, `Overview`, and `Detail`.
* **Visual:** Title banner (`FINANCIAL ANALYSIS REPORT`) paired with a dark-blue financial growth chart graphic.

### 2. Summary (`FINANCIAL LOAN ANALYSIS | Summary`)
Portfolio risk and loan status breakdown combining headline KPIs, good-versus-bad loan cards, a percentage donut chart, and a status summary table.

![Summary Page](summary.jpg)
* **Top KPI Strip:** Displays overall, MTD, and PMTD figures for applications, funded amount, received amount, average interest rate, and average DTI.
* **Good vs. Bad Loan KPI Cards:** Breaks down loan counts, funded amounts, and received amounts across good and bad loan classifications (`96.19%` good loan share vs. `3.81%` bad loan share).
* **Donut Breakdown:** Compares `Bad Loan %` (`3.81%`) against `Good Loan %` (`96.19%`).
* **Loan Status Summary Table:** Compares `Loan_status` (`Fully Paid`, `Charged Off`, `Current`) and `Good vs Bad` mapping across `Total Loan Applications`, `Total Funded Amount`, `Total Received amount`, `Sum of Installment`, `Sum of total_acc`, and `Sum of total_payment`.

### 3. Overview (`FINANCIAL LOAN ANALYSIS | Overview`)
Borrower and loan attribute breakdown showing how applications and received funds distribute across tenure, term length, housing, time, and verification status.

![Overview Page](overview.jpg)
* **Top KPI Strip:** Repeats the 5 core portfolio KPIs with MTD and PMTD comparisons.
* **Total Loan Applications by Employee Length:** Horizontal bar chart ranking application volume from `10+ years` (`6.3bn`) down through `< 1 year` (`2.9bn`), `2 years` (`2.9bn`), `3 years` (`2.7bn`), and shorter tenure brackets.
* **Total Received amount by term:** Donut chart comparing `36 months` (`$294.71M`, `62.3%`) and `60 months` (`$178...`, `37...%`).
* **Total Received amount by Home_ownership:** Treemap comparing `MORTGAGE` (`$238.47M`) and `RENT` (`$201.82M`).
* **Total Received Amount by Month:** Line chart tracing monthly received amounts from January (`$28M`) through December (`$58M`).
* **Total Received amount by verification_status:** Donut chart splitting received funds across `Source Verified` (`$214.61M`, `45.36%`), `Not Verified` (`$150.91M`, `31.9%`), and `Verified` (`$107.55M`, `22.74%`).

### 4. Detail (`FINANCIAL LOAN ANALYSIS | DETAILS`)
Granular loan-level record view for inspecting individual applications alongside global slicers and headline KPIs.

![Detail Page](detail.jpg)
* **Top KPI Strip:** Repeats the 5 core portfolio KPIs with MTD and PMTD comparisons.
* **Loan-Level Transaction Table:** Displays individual loan records with `Id`, `Purpose` (`car`, `small business`, `home improvement`, `Debt consolidation`, `major purchase`, `other`), `Home_ownership`, `Grade`, `Sub_grade`, `Issue_date`, `Total Funded Amount`, `Total Received amount`, `Int_rate`, and `Installment`, plus a bottom totals row.

## Data & Modeling Notes

* **Time Intelligence:** Uses Month-to-Date (`MTD`) and Previous Month-to-Date (`PMTD`) comparisons alongside monthly and `Issue_date` fields.
* **Risk & Portfolio Segmentation:** Classifies loans by `Grade` / `Sub_grade`, `Loan_status`, and a `Good vs Bad` loan grouping, while tracking borrower attributes (`Home_ownership`, employee length, verification status, DTI) and loan terms (`36 months` vs. `60 months`, `Purpose`).
```[cite: 12, 13, 14, 15]
