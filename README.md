# Retail Sales Performance Analysis

An exploratory data analysis project using Python to examine simulated retail transactions across Nairobi, Mombasa, and Kisumu. The workflow covers data inspection, cleaning, validation, revenue analysis, visualisation, and business-focused reporting.

> **Data disclosure:** This project uses a small synthetic dataset created for learning and portfolio demonstration. It does not contain actual company or customer financial records. One transaction has a missing quantity, so all revenue totals below refer to known revenue rather than confirmed actual total revenue.

## Business Problem

A multi-branch retailer wants to understand how sales performance differs across its branches, products, customer types, and payment methods. The analysis also examines revenue over time and identifies data-quality issues that affect reporting reliability.

## Objectives

- Inspect raw transaction data for missing values, duplicates, inconsistent categories, and data-type issues.
- Clean and validate the data while preserving unresolved information.
- Calculate revenue only where quantity and unit price are available.
- Compare known revenue across branches, products, customer types, and payment methods.
- Examine daily and weekly revenue patterns and transaction-value distributions.
- Communicate findings, recommendations, assumptions, and limitations.

## Dataset

The synthetic dataset contains 21 raw rows and 8 columns. After removing one assumed exact duplicate, 20 records remain. The data covers 3–21 January 2026.

| Field | Description |
|---|---|
| `Order_ID` | Transaction identifier |
| `Date` | Transaction date |
| `Branch` | Nairobi, Mombasa, or Kisumu |
| `Product` | Product purchased |
| `Units_Sold` | Quantity purchased |
| `Unit_Price` | Unit price in Kenyan shillings (KSh) |
| `Payment_Method` | Recorded payment method |
| `Customer_Type` | New, Regular, or Unknown |

### Data-quality decisions

- One exact duplicate row for `Order_ID` 1019 was removed on the assumption that it was accidental. In a real business setting, duplicate identifiers should be checked against source records.
- The missing customer type for `Order_ID` 1020 was labelled `Unknown`; the transaction was retained.
- The missing quantity for `Order_ID` 1015 was left unresolved rather than imputed or set to zero. Its revenue is therefore unknown.
- Branch labels were standardised, the comma in the `60,000` unit-price value was removed, and dates were converted to datetime values.
- The raw CSV was preserved; cleaning was performed on a separate working copy.

## Analytical Workflow

1. **Inspection:** Reviewed dimensions, columns, data types, missing values, duplicates, category consistency, and descriptive statistics.
2. **Cleaning:** Addressed formatting and completeness issues while documenting assumptions and retaining unresolved quantity information.
3. **Validation:** Checked record counts, duplicate status, branch labels, data types, and remaining missing values.
4. **Revenue calculation:** Calculated revenue as `Units_Sold × Unit_Price` only for records with known quantities.
5. **Exploratory analysis:** Compared branch, product, customer-type, and payment-method performance; examined daily and weekly revenue; and assessed transaction-value distributions.
6. **Communication:** Generated visualisations and prepared a written EDA report.

## Key Findings

The following results describe the 19 transactions with calculable revenue, not all 20 cleaned records.

| Area | Finding |
|---|---|
| Overall | KSh 1,448,000 known revenue; average known transaction revenue of KSh 76,210.53 |
| Branch | Nairobi recorded the highest known revenue at KSh 539,000 |
| Product | Phones generated KSh 575,000, representing 39.71% of known revenue |
| Customer type | Regular customers contributed KSh 784,000 (54.14%); New customers had a higher average transaction value |
| Payment method | M-Pesa recorded the highest known revenue at KSh 549,000; Cash had the highest average transaction value at KSh 87,600 |
| Data completeness | One transaction has a missing quantity, so actual total revenue remains unknown |

### Interpretation

- Nairobi leads on total known revenue, while Kisumu has the highest average known transaction value among its valid revenue records. These measures describe different aspects of performance.
- Phones and laptops together account for 68.72% of known revenue. This is a revenue-contribution result, not a profitability result.
- Regular customers contribute the largest total revenue, while New customers have a higher average transaction value in this small dataset. Unique customer identifiers and purchase histories are unavailable, so retention cannot be measured.
- Payment-method differences are descriptive; they do not establish that a payment method causes higher or lower spending.
- The time period is short, includes partial weeks, and contains an incomplete transaction. It cannot establish a sustained sales trend.

## Visualisations

The notebook generates the following figures in `visuals/`.

### Revenue by branch
![Revenue by branch](visuals/01_revenue_by_branch.png)

### Revenue by product
![Revenue by product](visuals/02_revenue_by_product.png)

### Revenue by customer type and product
![Revenue by customer type and product](visuals/03_customer_type_by_product.png)

### Revenue by payment method
![Revenue by payment method](visuals/04_revenue_by_payment_method.png)

### Daily revenue
![Daily revenue trend](visuals/05_daily_revenue_trend.png)

### Weekly revenue
![Weekly revenue trend](visuals/06_weekly_revenue_trend.png)

### Transaction revenue distribution
![Transaction revenue histogram](visuals/07_transaction_revenue_histogram.png)

![Transaction revenue boxplot](visuals/08_transaction_revenue_boxplot.png)

## Business Recommendations

1. Investigate the drivers of Nairobi's higher total known revenue while comparing transaction volume and average transaction value across branches.
2. Review phone and laptop availability, pricing, and sales patterns because these products account for a large share of known revenue.
3. Examine the needs and purchasing patterns of both New and Regular customers before designing segment-specific promotions.
4. Monitor payment-method performance over a longer period before making operational changes based on these descriptive differences.
5. Improve transaction capture by making quantity mandatory, validating unit prices and branch names, and checking duplicate order identifiers.
6. Add product cost, discounts, returns, and operating-cost data in a future analysis to support margin and profitability assessment.

## Limitations

- The dataset is synthetic and very small; findings are illustrative and should not be generalised to a real retailer.
- One quantity is missing (`Order_ID` 1015), leaving its revenue unknown. KSh 1,448,000 is known revenue, not confirmed actual total revenue.
- Duplicate removal for `Order_ID` 1019 is based on an explicit assumption that the repeated row is accidental.
- The analysis covers fewer than three weeks, including partial weeks, so it cannot establish seasonality or long-term trends.
- No unique customer IDs or customer histories are available; retention and repeat-purchase rates cannot be calculated.
- No cost, margin, discount, refund, or expense data are available; revenue must not be interpreted as profit.
- The observed relationships are descriptive and do not demonstrate causation.

## Tools and Technologies

- Python
- pandas
- Matplotlib
- Jupyter Notebook
- Git and GitHub

## Repository Structure

```text
retail-sales-performance-analysis/
├── data/
│   ├── retail_sales_raw.csv
│   └── retail_sales_clean.csv
├── notebooks/
│   └── 01_data_inspection.ipynb
├── reports/
│   └── eda_report.md
├── visuals/
│   ├── 01_revenue_by_branch.png
│   ├── 02_revenue_by_product.png
│   ├── 03_customer_type_by_product.png
│   ├── 04_revenue_by_payment_method.png
│   ├── 05_daily_revenue_trend.png
│   ├── 06_weekly_revenue_trend.png
│   ├── 07_transaction_revenue_histogram.png
│   └── 08_transaction_revenue_boxplot.png
├── .gitignore
├── requirements.txt
└── README.md
```

## Run the Project

### 1. Clone the repository

```bash
git clone https://github.com/Mwauramos/retail-sales-performance-analysis.git
cd retail-sales-performance-analysis
```

### 2. Create and activate a virtual environment

Windows PowerShell:

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
```

macOS/Linux:

```bash
python -m venv .venv
source .venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Run the notebook

Open `notebooks/01_data_inspection.ipynb` in Jupyter or VS Code, select the project's Python environment, and run all cells from top to bottom.

The notebook reads the raw data from `data/`, saves the cleaned dataset to `data/retail_sales_clean.csv`, and generates the figures in `visuals/`.

## Project Outputs

- Reproducible Jupyter notebook containing inspection, cleaning, analysis, and visualisation.
- Cleaned transaction dataset.
- Eight generated visualisations.
- Written exploratory data analysis report.

---

This project demonstrates practical data analysis, transparent data-quality decisions, reproducible workflows, and clear communication of evidence and limitations.
