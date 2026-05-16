
# Retail Sales Data Cleaning & Exploratory Data Analysis

## Project Overview

This project demonstrates an end-to-end retail sales data cleaning and exploratory data analysis workflow using Python and Pandas.

The objective was to transform a raw, inconsistent retail transaction dataset into a reliable, analysis-ready dataset through structured data quality investigation, business-rule validation, and exploratory analysis.

The project simulates a real-world data analyst workflow involving:

* data auditing,
* missing value investigation,
* duplicate removal,
* transactional value reconstruction,
* outlier analysis,
* data validation,
* business insight generation,
* and professional project documentation.

---

# Business Problem

Retail businesses rely heavily on accurate transactional data for:

* revenue reporting,
* customer behavior analysis,
* inventory planning,
* and business decision-making.

However, raw datasets often contain:

* missing values,
* duplicate records,
* inconsistent datatypes,
* invalid transactional relationships,
* and unreliable categorical information.

The goal of this project was to:

1. identify data quality issues,
2. investigate their root causes,
3. apply suitable cleaning strategies,
4. validate analytical reliability,
5. and uncover meaningful business insights through EDA.

---

# Dataset Information

## Dataset Features

| Column Name      | Description                   |
| ---------------- | ----------------------------- |
| Transaction ID   | Unique transaction identifier |
| Customer ID      | Unique customer identifier    |
| Category         | Product category              |
| Item             | Purchased product/item        |
| Price Per Unit   | Unit price of item            |
| Quantity         | Quantity purchased            |
| Total Spent      | Total transaction amount      |
| Payment Method   | Customer payment mode         |
| Location         | Purchase channel/location     |
| Transaction Date | Transaction date              |
| Discount Applied | Discount status               |

---

# Project Workflow

```text
Raw Dataset
    ↓
Initial Data Audit
    ↓
Missing Value Investigation
    ↓
Business Rule Validation
    ↓
Duplicate Removal
    ↓
Transactional Value Reconstruction
    ↓
Outlier Investigation
    ↓
Datatype Standardization
    ↓
Final Validation
    ↓
Exploratory Data Analysis
    ↓
Business Insights
```

---

# Data Cleaning Process

## 1. Initial Data Audit

Performed:

* dataset inspection,
* missing value analysis,
* duplicate detection,
* datatype validation,
* and statistical overview.

Key Issues Identified:

* Missing values in transactional columns
* Missing categorical values
* Duplicate records
* Incorrect datatypes
* Potential outliers in sales transactions

---

## 2. Missing Value Investigation

A detailed investigation was conducted to determine whether missing values could be:

* logically reconstructed,
* statistically imputed,
* or safely removed.

A critical business relationship was identified:

```text
Total Spent = Price Per Unit × Quantity
```

This relationship enabled recovery of missing transactional values using business-rule validation instead of arbitrary statistical imputation.

---

## 3. Duplicate Removal

Duplicate transactional records were identified and removed to prevent:

* inflated revenue calculations,
* duplicate customer activity,
* and inaccurate analytical reporting.

---

## 4. Transactional Value Reconstruction

Missing values in:

* `Price Per Unit`,
* `Quantity`,
* and `Total Spent`

were reconstructed wherever possible using business logic.

This approach preserved transactional integrity and reduced dependency on artificial statistical filling methods.

---

## 5. Handling Irrecoverable Missing Data

Rows containing insufficient information for reliable reconstruction were removed to maintain analytical reliability.

Categorical missing values were handled using explicit placeholders such as:

```text
Unknown
```

This preserved transparency without introducing misleading assumptions.

---

## 6. Outlier Investigation

The IQR method was used to investigate outliers in:

* Price Per Unit,
* Quantity,
* and Total Spent.

High-value transactions were retained after validating them as legitimate business behavior rather than erroneous records.

---

## 7. Datatype & Consistency Standardization

Performed:

* datetime conversion,
* categorical consistency validation,
* whitespace handling,
* and datatype correction.

This improved reporting consistency and analytical reliability.

---

# Final Validation

Post-cleaning validation confirmed:

* zero duplicate rows,
* zero missing values,
* corrected datatypes,
* standardized categorical values,
* and consistent transactional structure.

The cleaned dataset became suitable for:

* exploratory analysis,
* dashboard development,
* and business reporting.

---

# Exploratory Data Analysis (EDA)

The cleaned dataset was analyzed to uncover:

* sales trends,
* customer purchasing behavior,
* category performance,
* and business insights.

---

# Key Business Questions Explored

* Which product categories generate the highest revenue?
* Which payment methods are most commonly used?
* How do monthly sales trends behave over time?
* Does discount application influence customer spending?
* Which items are sold most frequently?
* How does customer purchasing behavior vary across categories?

---

# Visualizations & Insights

## Missing Value Analysis

![Missing Value Analysis](visuals/missing_values_chart.png)

### Insight

Significant missing values were identified in transactional columns such as:

* Price Per Unit,
* Quantity,
* and Total Spent.

Business-rule reconstruction was used wherever possible to recover missing transactional information.

---

## Monthly Sales Trend

![Monthly Sales Trend](visuals/monthly_sales_trend.png)

### Insight

Monthly revenue remained relatively stable throughout the observed period, indicating:

* consistent customer purchasing behavior,
* stable sales performance,
* and predictable revenue generation.

Seasonal revenue spikes may indicate promotional or high-demand periods.

---

## Sales by Category

![Sales by Category](visuals/sales_by_category.png)

### Insight

Sales contribution varied across product categories, revealing differences in customer demand and purchasing behavior.

High-performing categories may represent:

* core revenue drivers,
* strong consumer demand,
* and opportunities for inventory prioritization.

---

## Payment Method Analysis

![Payment Method Analysis](visuals/payment_method_analysis.png)

### Insight

Cash emerged as the most frequently used payment method, followed closely by Digital Wallet and Credit Card transactions.

The balanced distribution across payment methods suggests broad customer adaptability across transaction channels.

The strong adoption of Digital Wallet payments may indicate increasing preference for contactless and convenient payment solutions.

---

## Top Selling Items

![Top Selling Items](visuals/top_selling_items.png)

### Insight

Milk, beverage, food, and furniture-related products appeared frequently among top-selling items.

The large quantity associated with "Unknown" items highlighted the importance of improving upstream data collection quality.

---

# Tools & Technologies Used

| Tool / Library   | Purpose                                  |
| ---------------- | ---------------------------------------- |
| Python           | Data analysis workflow                   |
| Pandas           | Data cleaning & manipulation             |
| NumPy            | Numerical operations                     |
| Matplotlib       | Data visualization                       |
| Jupyter Notebook | Analysis environment                     |
| Git & GitHub     | Version control & portfolio presentation |

---

# Skills Demonstrated

## Data Cleaning Skills

* Missing value handling
* Duplicate removal
* Business-rule validation
* Data reconstruction
* Outlier investigation
* Datatype standardization
* Data quality validation

## Data Analysis Skills

* Exploratory Data Analysis (EDA)
* Trend analysis
* Category analysis
* Customer behavior analysis
* Visualization & reporting
* Business insight generation

## Professional Workflow Skills

* Documentation
* Analytical storytelling
* GitHub project structuring
* Reproducible workflow design

---

# Project Structure

```text
retail-sales-data-cleaning-analysis/
│
├── data/
│   ├── raw/
│   │   └── retail_sales_dirty.csv
│   │
│   └── cleaned/
│       └── cleaned_retail_sales.csv
│
├── notebooks/
│   ├── data_cleaning_analysis.ipynb
│   └── retail_sales_eda.ipynb
│
├── reports/
│   ├── data_quality_report.md
│   ├── cleaning_summary.md
│   └── eda_insights_report.md
│
├── visuals/
│   ├── missing_values_chart.png
│   ├── monthly_sales_trend.png
│   ├── sales_by_category.png
│   ├── payment_method_analysis.png
│   └── top_selling_items.png
│
├── requirements.txt
│
└── README.md
```

---

# Key Learnings

* Importance of structured data quality investigation
* Real-world handling of missing transactional data
* Difference between statistical imputation and business-rule reconstruction
* Business interpretation of exploratory analysis
* Professional documentation practices for analytical projects
* End-to-end project organization for portfolio presentation

---

# Future Enhancements

Potential future improvements include:

* Power BI dashboard development
* Customer segmentation analysis
* Sales forecasting
* Automated data quality pipeline creation
* Advanced statistical analysis
* SQL integration for scalable analysis workflows

---

# Conclusion

This project demonstrates a complete analytical workflow starting from raw transactional data to validated business insights.

The project emphasizes:

* analytical thinking,
* business reasoning,
* professional documentation,
* and structured problem-solving.

It reflects real-world data analyst responsibilities involving:

* data quality management,
* exploratory analysis,
* and insight communication.

---

# Author

Harshvardhan Patil

Aspiring Data Analyst

Skills:

* Python
* Pandas
* SQL
* Power BI
* Excel
* Data Cleaning
* Exploratory Data Analysis

# retail-sales-data-cleaning-analysis
End-to-end retail sales data cleaning and exploratory data analysis project using Python, Pandas, and business-rule validation techniques.

