# Online Retail Data Quality Reporting

## Project Overview

An end-to-end Data Quality Reporting (DQR) project using SQL Server and Microsoft Power BI to assess, monitor and communicate data quality issues within transactional retail data.

The project focuses on identifying data quality exceptions, categorising them against established data quality dimensions, and translating the findings into actionable insights through an interactive Power BI dashboard.

## Tools & Technologies

| Tool | Application |
|---|---|
| SQL Server | Data exploration, validation, exception identification and data modelling |
| Microsoft Power BI | Data modelling, DAX calculations and interactive reporting |
| DAX | Data quality measures and weighted scoring |

## Dataset

**Source:** Online Retail dataset

- Total records: 541,909
- Data type: Transactional retail data
- Key fields: Invoice number, stock code, product description, quantity, invoice date, unit price, customer ID and country.

## Project Workflow

### 1. Exploratory Data Analysis
Profiled the source dataset to investigate missing values, duplicate records, transaction quantities, unit prices, invoice dates and country information.

### 2. Data Quality Validation
Developed SQL logic to identify and classify exceptions across relevant transaction fields.

### 3. Exception Identification
Created SQL views to identify individual records with data quality issues, including missing information, unusual values and excess duplicate records.

### 4. Data Quality Dimensions
Established a dimension framework and issue mapping structure to associate identified exceptions with relevant data quality dimensions.

### 5. Power BI Reporting
Developed an interactive dashboard to monitor data quality indicators, exception categories, trends, geographical distribution and dimension-level scores.

## Data Quality Dimensions

The project incorporates seven data quality dimensions:

- Accuracy
- Completeness
- Uniqueness
- Consistency
- Validity
- Timeliness
- Integrity

Timeliness and Integrity are included in the framework but are not assessed in the current overall score due to insufficient supporting data and business rules.

## Data Quality Scoring Methodology

Five dimensions contribute to the weighted overall Data Quality Report score.

| Dimension | Weight |
|---|---:|
| Validity | 25% |
| Consistency | 25% |
| Accuracy | 20% |
| Completeness | 15% |
| Uniqueness | 15% |
| **Total** | **100%** |

Dimension scores are calculated using the proportion of valid records or assessed field values, depending on the dimension.

Completeness is assessed across selected field values, while the other scored dimensions use transaction records as their assessment base.

## SQL Repository Structure

The `sql/` directory contains the SQL development scripts:

- Exploratory Data Analysis
- Initial Exceptions View
- Refined Exceptions View
- Data Quality Dimensions and Mapping
- Mapped Exceptions View

## Project Status

The SQL development and Power BI reporting components have been developed for the current project scope. The repository documents the analytical process, validation logic and reporting approach.

---

**Developed by:** Koketso Semenya  
**Focus areas:** Data Analytics | Data Quality | Business Intelligence | SQL | PowerBI
