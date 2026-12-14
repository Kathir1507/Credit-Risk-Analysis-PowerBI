# Credit Risk & Loan Performance Monitor

An interactive Power BI dashboard designed to track, analyze, and monitor loan origination volume, borrower credit quality, repayment status, and default risk. This report transforms large-scale lending records into clear executive KPIs and visual breakdowns to support credit risk evaluation and portfolio management.

![Credit Risk & Loan Performance Monitor](assets/dashboard-preview.png)

## Key Performance Indicators (KPIs)

The top summary banner tracks five core portfolio metrics across the dataset:

* **Good Loan %:** 87.87%
* **Total Loan Applications:** 2M
* **Bad Loan Applications:** 267K
* **Total Funded Amount:** 33bn
* **Bad Loan %:** 12.13%

## Dashboard Visuals and Analytical Breakdown

* **Credit Grade Performance (Horizontal Stacked Bar Chart):** Evaluates application volume and loan outcomes across credit grades **A** through **G**, segmented by loan status:
  * **Grade B:** 649K total applications (337K Fully Paid, 260K Current, 52K Charged Off)
  * **Grade C:** 632K total applications (294K Fully Paid, 253K Current, 85K Charged Off)
  * **Grade A:** 423K total applications (217K Fully Paid, 192K Current, plus minimal Charged Off volume)
  * **Grade D:** 314K total applications (139K Fully Paid, 114K Current, 61K Charged Off)
  * **Grade E:** 131K total applications (57K Fully Paid, 38K Current, 36K Charged Off)
  * **Grade F:** 40K total applications
  * **Grade G:** 12K total applications
* **Portfolio Risk Distribution (Donut Chart):** Breaks down overall loan status across the portfolio into **Fully Paid** (48.45%), **Current** (39.42%), and **Charged Off** (12.13%), directly reconciling the 87.87% good loan rate against the 12.13% bad loan rate.
* **Monthly Lending Volume (Line Chart):** Tracks monthly funded loan volume from January through December, ranging from **2.3bn** in February to a seasonal peak of **3.3bn** in October, with strong volume in March (2.9bn), July (3.0bn), August (2.9bn), and November (3.0bn).

## Interactive Slicers and Filtering

The left navigation panel provides three dynamic filters to slice all visuals across the report:

* **Select Loan Term:** Toggle buttons to isolate **36-month** or **60-month** loan terms.
* **Select Income Bracket:** Checkbox filters to segment borrowers by **Low Income**, **Middle Income**, and **High Income**.
* **Select State:** Scrollable multi-select list of U.S. states (including AK, AL, AR, AZ, CA, CO, CT, DC, and others) for geographic lending and risk analysis.

## Data Preparation, Modeling, and Deployment

* **Data Integration and Cleaning:** Imported and standardized loan application data in Power Query Editor to ensure consistent status categories, clean numeric fields, and reliable reporting.
* **Data Modeling and DAX:** Built custom DAX measures to calculate Good Loan %, Bad Loan %, Total Funded Amount, and status-level application counts dynamically across filter selections.
* **Report Design and Formatting:** Designed a cohesive executive layout featuring top KPI cards, rounded visual containers, clear risk-based color encoding, and interactive slicers.
* **Power BI Service and Export:** Structured for publishing to Power BI Service with support for scheduled refreshes, live dashboard pinning, stakeholder sharing, and exporting to PowerPoint (PPT), PDF, and PBIX formats.

## Getting Started

1. **Clone the Repository:**
   ```bash
   git clone [https://github.com/your-username/Credit-Risk-Loan-Performance-Monitor.git](https://github.com/your-username/Credit-Risk-Loan-Performance-Monitor.git)
