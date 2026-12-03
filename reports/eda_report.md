# Retail Sales Performance Analysis

## 1. Business Problem

### 1.1 Background

A multi-branch retailer operating across Nairobi, Mombasa, and Kisumu wants to evaluate recent sales performance, identify data-quality gaps in its sales records, and uncover practical opportunities to increase revenue.

Looking only at headline revenue totals can hide important operational differences, such as whether a branch relies on high order counts or higher average transaction values, whether revenue is driven by high-volume lower-priced items or higher-value products, and how customer segments and payment methods contribute to sales.

**Data source:** This analysis uses a synthetic retail sales dataset containing 21 raw records. After removing one assumed duplicate, 20 records remain. The dataset does not represent actual company financial records. Findings demonstrate an analytical workflow and should not be interpreted as the performance of a real retailer.

### 1.2 Analytical Objectives

The analysis addresses the following questions:

1. How do revenue, transaction counts and average transaction values compare across branches?
2. Which products generate the highest revenue and unit sales?
3. How does revenue differ between new and regular customers?
4. Which payment methods account for the highest revenue?
5. How does revenue vary across daily and weekly reporting periods?
6. What practical business improvements can be proposed from the findings?
7. What data-quality improvements would strengthen future reporting?

---

## 2. Dataset Overview

### 2.1 Data Source

The dataset is a simulated retail transactions dataset created to model sales activity across Nairobi, Mombasa and Kisumu.

The raw file (`retail_sales_raw.csv`) contains 21 records. One exact duplicate entry for Order_ID 1019 was assumed to be accidental and removed, leaving 20 records in the cleaned dataset.

### 2.2 Dataset Structure

The cleaned dataset covers 3–21 January 2026 and contains three branches and four product categories.

| Attribute | Value |
|---|---:|
| Original records | 21 |
| Records after duplicate removal | 20 |
| Columns | 8 |
| Branches | 3 |
| Products | 4 |
| Date range | 3–21 January 2026 |
| Transactions with calculable revenue | 19 |

One transaction, Order_ID 1015, has a missing `Units_Sold` value. Its revenue therefore cannot be calculated.

### 2.3 Variables and Descriptions

| Variable | Data type / role | Description |
|---|---|---|
| `Order_ID` | Integer identifier | Transaction identifier |
| `Date` | Datetime | Transaction date |
| `Branch` | Categorical | Retail branch |
| `Product` | Categorical | Product purchased |
| `Units_Sold` | Numeric | Quantity purchased |
| `Unit_Price` | Integer | Price per unit in KSh |
| `Payment_Method` | Categorical | Payment method |
| `Customer_Type` | Categorical | New, Regular or Unknown |

`Order_ID` is an identifier rather than a quantitative measurement. Although it is stored numerically, mathematical operations on its values do not provide meaningful sales insights.

### 2.4 Scope of Analysis

The analysis covers:

- Branch revenue, transaction counts and average transaction revenue.
- Product revenue and unit volume.
- Customer-type revenue contributions and product-level patterns.
- Revenue and transaction counts by payment method.
- Daily and weekly revenue trends.
- Transaction revenue distributions using descriptive statistics and visualisations.

Revenue is calculated as:

`Revenue = Units_Sold × Unit_Price`

All aggregate revenue figures represent **known revenue from transactions with recorded quantities**. They do not represent guaranteed actual total revenue because one transaction has incomplete quantity information.

---

## 3. Data Quality Assessment

### 3.1 Initial Data Inspection

The raw dataset was inspected using pandas functions including `head()`, `shape`, `columns`, `info()`, `isnull().sum()`, `duplicated()`, `value_counts()`, `unique()` and `describe()`.

The initial inspection identified missing values, an exact duplicate, inconsistent branch naming, inconsistent unit-price formatting and a date column stored as strings.

### 3.2 Identified Data Quality Issues

| Issue | Finding | Treatment |
|---|---|---|
| Missing quantity | Order_ID 1015 | Retained as missing |
| Missing customer type | Order_ID 1020 | Replaced with `Unknown` |
| Exact duplicate | Order_ID 1019 | One assumed duplicate removed |
| Inconsistent branch naming | `mombasa` | Standardised to `Mombasa` |
| Inconsistent price formatting | `60,000` | Comma removed; converted to integer |
| Date stored as string | `Date` column | Converted to datetime |

### 3.3 Data Cleaning Procedures

Cleaning was performed on a copy of the original DataFrame to preserve the raw data.

**Missing quantity:** Order_ID 1015 had no recorded quantity. The missing value was not replaced with the mean, median or zero because none of these values could establish the actual quantity sold. The record was retained but excluded from calculations requiring known revenue.

**Missing customer type:** Order_ID 1020 had no customer classification. It was assigned `Unknown` to retain the transaction without guessing whether the customer was new or regular.

**Duplicate record:** Two identical rows appeared for Order_ID 1019. One was removed under the assumption that it was an accidental duplicate.

**Branch standardisation:** Branch labels were standardised using string cleaning and title case so that the lowercase `mombasa` entry was grouped with `Mombasa`.

**Price conversion:** Commas were removed from the `Unit_Price` column and the values converted to integers to enable multiplication and aggregation.

**Date conversion:** The date column was converted to datetime to support chronological sorting and time-based analysis.

### 3.4 Final Data Validation

Post-cleaning checks confirmed:

- 20 records remained across 8 columns.
- No exact duplicate rows remained.
- Branch names were standardised.
- `Unit_Price` was numeric.
- `Date` was stored as datetime.
- `Customer_Type` had no remaining missing values.
- `Units_Sold` retained one missing value for Order_ID 1015.

Consequently, 19 of the 20 cleaned transactions had calculable revenue.

---

## 4. Exploratory Data Analysis

### 4.1 Overall Sales Performance

Across the 20 cleaned records, 19 transactions had calculable revenue.

| Metric | Result |
|---|---:|
| Cleaned records | 20 |
| Transactions with known revenue | 19 |
| Total known revenue | KSh 1,448,000 |
| Average known transaction revenue | KSh 76,210.53 |

The dataset recorded KSh 1,448,000 in known revenue, with an average of KSh 76,210.53 per transaction among the 19 transactions with calculable revenue.

The distinction between known and actual revenue is important. The actual total may be higher because Order_ID 1015 has a missing quantity. Its contribution cannot be established until the original quantity is verified.

### 4.2 Branch Performance Analysis

| Branch | Known revenue | Transaction records | Valid revenue records | Average known revenue |
|---|---:|---:|---:|---:|
| Nairobi | KSh 539,000 | 7 | 7 | KSh 77,000 |
| Mombasa | KSh 490,000 | 7 | 7 | KSh 70,000 |
| Kisumu | KSh 419,000 | 6 | 5 | KSh 83,800 |

![Known Revenue by Branch](../visuals/01_revenue_by_branch.png)

*Figure 1: Comparison of known revenue across the three branches.*

**Interpretation**

Nairobi generated the highest known revenue at KSh 539,000, followed by Mombasa at KSh 490,000 and Kisumu at KSh 419,000.

Nairobi and Mombasa each recorded seven transactions, but Nairobi generated KSh 49,000 more known revenue. This indicates a higher average transaction value in Nairobi during the observed period.

Kisumu recorded the highest average known transaction revenue at KSh 83,800. However, this average is based on only five transactions with calculable revenue because Order_ID 1015 has missing quantity data.

The results show why branch performance should not be judged using total revenue alone. Total revenue, transaction volume and average transaction revenue provide complementary perspectives.

### 4.3 Product Performance Analysis

| Product | Known revenue | Recorded units sold | Valid revenue records | Revenue share |
|---|---:|---:|---:|---:|
| Phone | KSh 575,000 | 23 | 5 | 39.71% |
| Laptop | KSh 420,000 | 7 | 5 | 29.01% |
| Monitor | KSh 255,000 | 17 | 5 | 17.61% |
| Tablet | KSh 198,000 | 11* | 4 | 13.67% |

*Tablet unit volume includes only transactions with recorded quantities. The quantity for Order_ID 1015 is missing.*

![Known Revenue by Product](../visuals/02_revenue_by_product.png)

*Figure 2: Known revenue contribution by product.*

**Interpretation**

Phones generated the highest known revenue at KSh 575,000, accounting for approximately 39.71% of total known revenue. Laptops ranked second at KSh 420,000, representing approximately 29.01%.

Together, phones and laptops contributed approximately 68.72% of known revenue. This indicates that these two product categories were the largest revenue contributors during the observed period.

Monitors generated KSh 255,000, while tablets contributed KSh 198,000 in known revenue. Tablet performance remains incomplete because one transaction has an unknown quantity.

The findings suggest that management could prioritise availability and sales monitoring for phones and laptops while investigating opportunities to improve the contribution of monitors and tablets.

Revenue should not be interpreted as profit. Product costs, margins, discounts and operating expenses were not available in the dataset.

### 4.4 Customer-Type Analysis

| Customer type | Known revenue | Transactions | Average revenue per transaction | Revenue share |
|---|---:|---:|---:|---:|
| Regular | KSh 784,000 | 11 | KSh 71,272.73 | 54.14% |
| New | KSh 634,000 | 8 | KSh 79,250 | 43.78% |
| Unknown | KSh 30,000 | 1 | KSh 30,000 | 2.07% |

![Revenue by Customer Type and Product](../visuals/03_customer_type_by_product.png)

*Figure 3: Revenue contribution by customer classification across product categories.*

**Interpretation**

Regular customers contributed the highest total known revenue at KSh 784,000, representing approximately 54.14% of known revenue.

New customers generated KSh 634,000, with an average transaction value of KSh 79,250 compared with KSh 71,272.73 for regular customers.

This suggests that new-customer transactions had a higher average value during the observed period, while regular customers contributed more cumulative revenue because they accounted for more transactions.

Phones generated KSh 400,000 in known revenue from new customers compared with KSh 175,000 from regular customers. In contrast, regular customers contributed more revenue in the laptop, monitor and tablet categories.

These patterns may help guide product-specific customer engagement strategies. However, the dataset has no unique customer identifiers or purchase histories. It is therefore not possible to establish customer retention, repeat purchase frequency or long-term customer value.

### 4.5 Payment-Method Analysis

| Payment method | Known revenue | Transactions | Average revenue per transaction |
|---|---:|---:|---:|
| M-Pesa | KSh 549,000 | 7 | KSh 78,428.57 |
| Card | KSh 461,000 | 7 | KSh 65,857.14 |
| Cash | KSh 438,000 | 6 | KSh 87,600 |

![Known Revenue by Payment Method](../visuals/04_revenue_by_payment_method.png)

*Figure 4: Known revenue contribution by payment method.*

**Interpretation**

M-Pesa generated the highest known revenue at KSh 549,000, followed by card payments at KSh 461,000 and cash payments at KSh 438,000.

Cash recorded the highest average transaction revenue at KSh 87,600, despite having the lowest transaction count among the three payment methods.

M-Pesa and card each recorded seven transactions, but M-Pesa generated KSh 88,000 more known revenue.

These results describe the payment patterns in the dataset. They do not establish that a particular payment method causes customers to spend more.

### 4.6 Revenue Trends Over Time

#### 4.6.1 Daily Revenue

![Daily Known Revenue Trend](../visuals/05_daily_revenue_trend.png)

*Figure 5: Daily known revenue across the reporting period.*

**Interpretation**

Daily revenue varied across the reporting period, with some dates recording substantially higher transaction values than others.

The highest daily known revenue was recorded on 3 January at KSh 245,000, followed by 7 January at KSh 150,000.

Daily variations may reflect differences in transaction volume, product mix and quantities purchased. However, the short observation period does not support conclusions about long-term seasonality or sustained growth.

The date associated with Order_ID 1015 has incomplete revenue information. Its actual daily revenue cannot be established.

#### 4.6.2 Weekly Revenue

| Week ending | Known revenue | Transactions with known revenue |
|---|---:|---:|
| 4 January 2026 | KSh 299,000 | 3 |
| 11 January 2026 | KSh 541,000 | 7 |
| 18 January 2026 | KSh 399,000 | 6 |
| 25 January 2026 | KSh 209,000 | 3 |
| **Total** | **KSh 1,448,000** | **19** |

![Weekly Known Revenue Trend](../visuals/06_weekly_revenue_trend.png)

*Figure 6: Weekly known revenue using Sunday-ending reporting periods.*

**Interpretation**

The week ending 11 January recorded the highest known revenue at KSh 541,000. The week ending 25 January recorded the lowest at KSh 209,000.

The first and last reporting weeks are partial periods because the dataset begins on 3 January and ends on 21 January. The weekly figures should therefore not be interpreted as directly comparable full-week performance.

The week ending 18 January also includes a transaction with missing quantity information. Its actual revenue may be higher than the recorded known revenue.

The results describe the observed reporting period but are insufficient to establish a sustained upward or downward sales trend.

### 4.7 Transaction Revenue Distribution

The distribution of transaction revenue provides additional information beyond total revenue and average transaction value. The histogram and boxplot help assess the spread of order values and identify potential differences between lower- and higher-value transactions.

#### 4.7.1 Overall Transaction Revenue Distribution

![Transaction Revenue Histogram](../visuals/07_transaction_revenue_histogram.png)

*Figure 7: Distribution of transaction revenue among transactions with known revenue.*

![Transaction Revenue Boxplot](../visuals/08_transaction_revenue_boxplot.png)

*Figure 8: Boxplot showing the spread of known transaction revenue.*

The analysis uses the 19 transactions with calculable revenue. The histogram shows how transaction values are distributed across the observed orders, while the boxplot provides a compact summary of the median, quartiles and potential extreme values.

The mean transaction revenue is KSh 76,210.53. It should be considered alongside the median because a small number of higher-value orders can influence the mean.

#### 4.7.2 Product-Level Revenue Distribution

Transaction revenue also varies by product because customers purchased different quantities at different fixed unit prices.

The product-level summary should be interpreted in the context of the dataset's fixed unit prices. Differences in transaction revenue therefore primarily reflect differences in quantities purchased rather than evidence of changing prices or discounts.

Tablet statistics are based on four transactions with known revenue rather than all five tablet records.

---

## 5. Business Recommendations

The findings suggest several practical actions that a retailer could investigate.

### 5.1 Prioritise High-Contributing Products

Phones and laptops contributed approximately 68.72% of known revenue. Management could monitor stock availability, product demand and supply continuity for these categories.

This should be balanced against product-level profitability. High revenue does not necessarily mean high profit.

### 5.2 Investigate Branch Performance

Nairobi generated the highest total known revenue, while Kisumu recorded the highest average transaction revenue among valid transactions.

Management could investigate whether differences reflect product mix, customer purchasing patterns, stock availability or other operational factors.

Kisumu's average should be treated cautiously because it is based on five valid revenue records.

### 5.3 Develop Customer-Segment Strategies

Regular customers generated the largest cumulative revenue, while new customers had the higher average transaction value.

Management could investigate customer engagement and product preferences across both groups. A more detailed customer database would be required to assess retention and long-term customer value.

### 5.4 Monitor Payment-Method Patterns

M-Pesa contributed the highest total known revenue, while cash had the highest average transaction value.

Management could monitor payment-method adoption and ensure that all supported payment channels remain reliable and convenient.

### 5.5 Improve Sales Data Capture

The missing quantity for Order_ID 1015 prevents complete revenue reporting. Management should strengthen transaction validation so that quantities and unit prices are recorded before sales records are finalised.

A formal duplicate-checking process should also distinguish accidental duplicates from legitimate multiple records.

### 5.6 Establish Consistent Performance Reporting

Regular reporting should monitor:

- Total revenue and transaction count.
- Average transaction value.
- Product revenue and unit volume.
- Branch performance.
- Customer-type contributions.
- Payment-method contributions.
- Missing values and duplicate records.

Using consistent reporting periods would make comparisons more meaningful.

---

## 6. Limitations

The analysis has several limitations:

1. **Synthetic dataset:** The data are simulated and do not represent actual retail operations.
2. **Small sample:** Only 20 cleaned transaction records are available, limiting the strength and generalisability of conclusions.
3. **Missing quantity:** Order_ID 1015 has no recorded quantity, so its revenue cannot be calculated.
4. **Limited reporting period:** The data cover less than one month and cannot establish long-term trends or seasonality.
5. **No cost information:** Cost of goods sold, operating expenses and product margins are unavailable. Revenue cannot be equated with profit.
6. **No unique customer identifiers:** Customer retention, repeat purchase behaviour and customer lifetime value cannot be measured.
7. **Limited operational context:** The dataset does not include stock levels, promotions, returns, discounts or marketing expenditure.
8. **Duplicate assumption:** One exact duplicate was removed under the assumption that it was accidental. In a real dataset, source verification would be necessary before removal.

These limitations mean the results should be interpreted as exploratory findings rather than definitive business conclusions.

---

## 7. Conclusion

This project demonstrates a complete exploratory retail sales analysis workflow, beginning with raw-data inspection and cleaning and progressing to revenue calculations, descriptive analysis, visualisation and business recommendations.

The 19 transactions with known revenue generated KSh 1,448,000. Nairobi recorded the highest total known revenue, phones were the largest product revenue contributor, regular customers generated the largest customer-type revenue contribution, and M-Pesa accounted for the highest payment-method revenue.

The analysis also demonstrates the importance of data quality. Missing transaction quantities, duplicate records and inconsistent formatting can affect the reliability of business reporting. Retaining unresolved missing values rather than inventing replacements helps preserve analytical integrity.

The next stage of this project could extend the analysis through an interactive Power BI dashboard, additional transaction data, product-cost information and customer-level records. Such additions would support deeper performance monitoring and more reliable business decisions.

---

## 8. Tools and Technologies

| Tool | Purpose |
|---|---|
| Python | Data analysis and workflow |
| pandas | Data inspection, cleaning and aggregation |
| NumPy | Numerical operations |
| Matplotlib | Data visualisation |
| Jupyter Notebook | Interactive analysis and documentation |
| Git and GitHub | Version control and project sharing |

The visualisations were generated from the cleaned dataset using Matplotlib and saved as PNG files in the project's `visuals/` directory.

## 9. Project Files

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
└── README.md
```
