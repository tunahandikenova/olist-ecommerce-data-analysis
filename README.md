# Brazilian E-Commerce Data Analysis | Olist

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)
![Plotly](https://img.shields.io/badge/Plotly-3F4F75?style=for-the-badge&logo=plotly&logoColor=white)
![Google Colab](https://img.shields.io/badge/Google_Colab-F9AB00?style=for-the-badge&logo=googlecolab&logoColor=white)

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/tunahandikenova/olist-ecommerce-data-analysis/blob/main/notebooks/olist_ecommerce_analysis.ipynb)

## Project Overview

An end-to-end exploratory data analysis and statistical investigation
of 99,441 orders from the Brazilian Olist e-commerce marketplace.

The project explores customer purchasing behavior, sales performance,
delivery efficiency and customer satisfaction through data cleaning,
feature engineering, exploratory data analysis and statistical
hypothesis testing.

The primary objective is to translate transactional data into
actionable business recommendations.

[View Full Analysis Notebook](notebooks/olist_ecommerce_analysis.ipynb)

---

## Key Business Insights

| KPI | Result |
|---|---:|
| Total Orders | 99,441 |
| Delivered Orders | 96,478 |
| Average Order Value (excluding freight) | BRL 137.04 |
| Median Order Value | BRL 86.58 |
| Average Delivery Duration | 12.56 days |
| On-Time Delivery Rate | 93.23% |
| Customer Satisfaction Rate | 77.05% |
| Average Review Score | 4.09 / 5 |

---

## Key Visualizations

### Delivery Performance and Customer Satisfaction

![Delivery Satisfaction](visuals/delivery_satisfaction.png)

Orders delivered on time or early received an average review
score of 4.29, compared with 2.27 for late deliveries.

### Order Value Distribution

![Order Price Distribution](visuals/order_price_distribution.png)

Order values exhibit a right-skewed distribution, with a
relatively small number of high-value orders.

### Top 10 Product Categories

![Top Categories](visuals/top_categories.png)

Home and lifestyle products are among the most frequently
ordered product categories.

### Payment Method Distribution

![Payment Distribution](visuals/payment_distribution.png)

Credit cards account for approximately 74.68% of orders
with recorded payment information.

### Correlation Analysis

![Correlation Heatmap](visuals/correlation_heatmap.png)

Longer delivery times and greater delays are associated
with lower customer review scores.

---

### Key Findings

- **Sales Concentration:** 7.94% of delivered orders accounted
  for 36.62% of total product sales value.
- **Delivery Performance:** Orders delivered on time or early
  received an average satisfaction score of 4.29, compared
  to 2.27 for late deliveries.
- **Payment Behavior:** Credit cards accounted for 74.68%
  of orders with payment records.
- **Product Performance:** Health & Beauty generated the
  highest product sales value, representing 9.33% of total sales.
- **Customer Behavior:** 76.55% of one-star reviews contained
  written comments, compared to 35.85% of five-star reviews.

---

## Business Questions

- How are order values distributed across the marketplace?
- Which product categories generate the highest sales?
- How concentrated is sales value among high-value orders?
- How does delivery performance relate to customer satisfaction?
- Is customer spending associated with satisfaction scores?
- Do average order values differ across product categories?
- Are payment methods associated with order completion rates?

---

## Tools & Technologies

| Technology | Application |
|---|---|
| Python | Data analysis and programming |
| Pandas | Data cleaning, transformation and aggregation |
| NumPy | Numerical operations and conditional logic |
| Matplotlib | Statistical visualization |
| Seaborn | Distribution and correlation analysis |
| Plotly Express | Interactive visualizations |
| SciPy | Statistical hypothesis testing |
| Statsmodels | Welch's ANOVA |
| Google Colab | Development environment |
| Git & GitHub | Version control and documentation |

---

## Dataset

The analysis uses seven relational datasets from the
Brazilian E-Commerce Public Dataset by Olist.

**Original Data Source:** [Olist Dataset on Kaggle](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)

The project uses a seven-table educational version of the dataset.
Results may differ slightly from other dataset versions.

| Dataset | Records | Description |
|---|---:|---|
| Customers | 99,441 | Customer information |
| Orders | 99,441 | Order status and timestamps |
| Order Items | 112,650 | Product prices and freight costs |
| Payments | 103,886 | Payment methods and installments |
| Reviews | 99,224 | Customer feedback and ratings |
| Products | 32,951 | Product attributes and categories |
| Sellers | 3,095 | Seller information |

---

## Data Architecture

The analysis preserves two distinct levels of granularity
to prevent duplicated transactions and inflated financial metrics.

```mermaid
flowchart TD
    A[Orders] --> H[Order-Level Dataset]
    B[Customers] --> H
    C[Order Items] --> D[Aggregated Items]
    D --> H
    E[Payments] --> F[Aggregated Payments]
    F --> H
    G[Reviews] --> I[Aggregated Reviews]
    I --> H
    H --> J[Feature Engineering]
    J --> K[Analytical Dataset]
    C --> L[Item-Level Dataset]
    M[Products] --> L
    N[Sellers] --> L
```

| Analytical Dataset | Granularity | Records |
|---|---|---:|
| df_analysis | One row per order | 99,441 |
| df_items_detail | One row per order item | 112,650 |

---

## Methodology

### 1. Data Preparation & Cleaning

- Data profiling and schema inspection
- Missing value analysis and treatment
- Duplicate record detection
- Primary and composite key validation
- Data type standardization
- Referential integrity checks
- Relationship validation before merging
- Order-level and item-level data integration

### 2. Feature Engineering

The following analytical features were created.

| Feature | Description |
|---|---|
| total_price | Aggregated product value per order |
| total_freight | Total freight cost per order |
| item_count | Number of items per order |
| unique_products | Number of distinct products |
| unique_sellers | Number of distinct sellers |
| total_payment | Total payment value per order |
| avg_review_score | Average review score per order |
| delivery_days | Actual delivery duration |
| delay_days | Difference between actual and estimated delivery dates |
| delivery_status | Early, On Time, Late or Unknown |
| satisfaction_status | Satisfied, Dissatisfied or Unknown |

### 3. Exploratory Data Analysis

- Descriptive statistics
- Distribution analysis using histograms and box plots
- Percentile analysis
- Interquartile Range (IQR) outlier detection
- Sales concentration analysis
- Product category performance ranking
- Payment method distribution
- Delivery performance analysis
- Customer satisfaction analysis

### 4. Correlation Analysis

Pearson and Spearman correlation coefficients were used
to investigate relationships between numerical variables.

| Variables | Method | Correlation |
|---|---|---:|
| Order Value vs. Delivery Duration | Pearson | 0.0556 |
| Order Value vs. Delivery Duration | Spearman | 0.1017 |
| Order Value vs. Customer Satisfaction | Spearman | -0.0291 |
| Delivery Duration vs. Customer Satisfaction | Spearman | -0.2348 |
| Delivery Delay vs. Customer Satisfaction | Spearman | -0.1762 |

Categorical variables were evaluated through group-level
comparisons of customer satisfaction scores.

---

## Statistical Hypothesis Testing

Three statistical hypotheses were evaluated using
a significance level of 0.05.

| Hypothesis | Statistical Test | Statistic | P-value | Decision |
|---|---|---:|---:|---|
| Delivery Timeliness & Satisfaction | Welch's T-Test | 100.7444 | < 0.001 | Reject H0 |
| Product Category & Order Value | Welch's ANOVA | 81.1712 | < 0.001 | Reject H0 |
| Payment Method & Order Completion | Chi-Square | 1.0540 | 0.3046 | Fail to reject H0 |

### H1 — Delivery Timeliness and Customer Satisfaction

| Delivery Status | Average Review Score |
|---|---:|
| On Time or Early | 4.29 |
| Late | 2.27 |

Orders delivered on or before the estimated date received
significantly higher satisfaction scores.

The observed difference was approximately **2.02 points**
on a five-point rating scale.

### H2 — Product Category and Order Value

Levene's test indicated unequal group variances.
Welch's ANOVA was therefore applied.

The results demonstrated statistically significant differences
in mean order values across the analyzed product categories.

### H3 — Payment Method and Order Completion

| Payment Method | Completion Rate |
|---|---:|
| Credit Card | 98.83% |
| Boleto | 98.74% |

The difference of 0.09 percentage points was not
statistically significant.

---

## Business Recommendations

### Improve Delivery Reliability

- Prioritize reducing late deliveries.
- Monitor delivery performance by seller and region.
- Improve estimated delivery date accuracy.
- Proactively communicate potential delivery delays.

### Focus on High-Value Orders

- Investigate purchasing patterns associated with high-value orders.
- Evaluate targeted marketing and customer retention strategies.
- Test premium delivery options for high-value transactions.

### Optimize Product Category Performance

- Prioritize product availability in high-volume categories.
- Investigate categories with relatively low satisfaction scores.
- Evaluate both order volume and sales contribution.

### Optimize Payment Experience

- Maintain reliable credit card payment infrastructure.
- Preserve alternative payment methods.
- Investigate additional drivers of order cancellation.

---

## KPI Definitions

| KPI | Calculation |
|---|---|
| Average Order Value | Total delivered product sales / Delivered orders |
| Delivery Duration | Actual delivery timestamp − Purchase timestamp |
| Delivery Delay | Actual delivery date − Estimated delivery date |
| On-Time Delivery Rate | Early and on-time deliveries / Orders with known delivery dates |
| Customer Satisfaction Rate | Orders with average review score ≥ 4 / Reviewed orders |
| Order Completion Rate | Delivered orders / Delivered, canceled and unavailable orders |

---

## Limitations

- Historical transactions may not reflect current market conditions.
- Missing customer reviews may introduce selection bias.
- Multiple reviews per order were aggregated using their mean.
- Product category analysis is subject to missing category information.
- Multi-category orders and small categories were excluded from ANOVA.
- Orders without a final status were excluded from the completion test.
- Observational data limits causal interpretation.
- Repeated customers may affect the independence of observations.

---

## Future Improvements

- RFM Customer Segmentation
- Customer Retention and Cohort Analysis
- Regional Logistics Performance Analysis
- Customer Review Sentiment Analysis
- Post-hoc Statistical Testing
- Late Delivery Prediction Using Machine Learning
- Interactive Power BI Dashboard
- Automated Data Pipeline Development

---

## How to Run

1. Download the Olist dataset.
2. Upload the seven required CSV files to Google Drive.
3. Open the analysis notebook using Google Colab.
4. Update the `data_path` variable to match your dataset directory.
5. Authorize Google Drive access.
6. Run all notebook cells sequentially.

### Required Python Libraries

```bash
pip install pandas numpy matplotlib seaborn plotly scipy statsmodels
```

### Required Dataset Files

```text
olist_customers_dataset.csv
olist_orders_dataset.csv
olist_order_items_dataset.csv
olist_order_payments_dataset.csv
olist_order_reviews_dataset.csv
olist_products_dataset.csv
olist_sellers_dataset.csv
```

---

## Author

**Tunahan Dikenova**

Industrial Engineer | Supply Chain Analyst | Data Analytics

[GitHub Profile](https://github.com/tunahandikenova)

---

*This project was developed for educational and portfolio purposes
using the Brazilian E-Commerce Public Dataset by Olist.*
