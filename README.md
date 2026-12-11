# FMCG ERP Analytics | SQL & Power BI

An end-to-end business intelligence project using synthetic ERP data to analyze sales performance, customer profitability, inventory management, manufacturing efficiency, delivery performance, returns, and supplier operations.

## Project Overview

This project simulates the operations of a fictional FMCG (Fast-Moving Consumer Goods) manufacturer operating across four factory and warehouse locations.

The objective is to transform raw ERP datasets into meaningful business insights using SQL and Power BI.

The project covers the complete analytics workflow, from data exploration and validation to SQL analysis and dashboard development.

## Business Objectives

The analysis focuses on answering important management questions:

- How are sales performing compared with the previous year?
- Which products and categories generate the highest revenue?
- Which customers contribute the most profitability?
- Are promotional discounts affecting profit margins?
- Which warehouses and carriers experience delivery delays?
- Where are inventory shortages and excess stock occurring?
- Which manufacturing plants have higher rejection rates and downtime?
- Which suppliers have poor delivery and quality performance?
- Which products and customers contribute most to returns?

## Tools & Technologies

| Tool | Purpose |
|---|---|
| SQL | Data cleaning, transformation and analysis |
| Microsoft SQL Server | Database management |
| Power BI | Interactive dashboards and visualization |
| Excel | Dataset inspection |
| GitHub | Project documentation and version control |

## Dataset Information

The project uses seven synthetic ERP datasets covering the period January 2024 – December 2025.

| Dataset | Records |
|---|---:|
| Customers | 12,000 |
| SalesOrderLines | 145,527 |
| DeliveryLines | 168,005 |
| ReturnLines | 20,188 |
| ProductionBatches | 58,480 |
| InventoryDaily | 175,440 |
| ProcurementReceipts | 17,544 |

**Total: 597,184 records**

The datasets contain fictional business entities and do not represent actual customer or company transactions.

All monetary values are in GBP (£), excluding VAT.

## Project Workflow

1. Data Exploration
   - Inspect all seven datasets.
   - Understand columns, data types and relationships.
   - Identify missing values and data quality issues.

2. Data Validation & Cleaning
   - Check primary and foreign keys.
   - Validate transaction relationships.
   - Handle inconsistent channel labels.
   - Review missing values and NULL fields.
   - Verify inventory and financial calculations.

3. SQL Analysis
   - Sales performance analysis.
   - Customer profitability analysis.
   - Product and category analysis.
   - Promotion effectiveness.
   - Delivery and service performance.
   - Inventory analysis.
   - Manufacturing and supplier performance.
   - Returns analysis.

4. Power BI Dashboard
   - Develop an interactive reporting dashboard.
   - Create relevant KPIs and visualizations.
   - Build relationships between analytical tables.
   - Enable filtering by date, product, customer, region and other business dimensions.

## Data Quality Validation

The supplied validation report confirms:

- Unique, non-null primary keys.
- Valid customer and transaction relationships.
- Valid delivery dates and invoice calculations.
- No overshipment.
- Reconciled inventory movements.
- Valid return quantities and credit calculations.
- Successful CSV round-trip checks.

Note: These checks were performed in Python before delivery. SQL Server import validation is a separate project step.

## Repository Structure

```text
FMCG-ERP-Analytics/
│
├──Data/
    │── Raw
│   ├── Customers.csv
│   ├── SalesOrderLines.csv
│   ├── DeliveryLines.csv
│   ├── ReturnLines.csv
│   ├── ProductionBatches.csv
│   ├── InventoryDaily.csv
│   └── ProcurementReceipts.csv
│
├── SQL/
│   └── SQL analysis scripts
│
├── PowerBI/
│   └── Dashboard.pbix
│
├── Documentation/
│   ├── DATA_DICTIONARY.md
│   ├── VALIDATION_REPORT.md
│   ├── MANAGEMENT_QUESTIONS.md
│   └── BUSINESS_RULES.md
│
├── Dashboard-Preview/
│
└── README.md

Adjust folder and filename references to match the actual uploaded files.

Expected Deliverables

Structured SQL database.

Data cleaning and validation queries.

Business analysis SQL scripts.

Interactive Power BI dashboard.

Business insights and recommendations.

Technical documentation.

Project Status

Work in progress.

The supplied synthetic datasets and documentation have been reviewed. SQL implementation, business analysis and dashboard development are separate stages of the project.

Disclaimer

This project is developed for educational and portfolio purposes using synthetic data. It does not represent the financial or operational performance of any real-world company.

Author: Kisun Ankit Kumar

Domain: Data Analytics | Business Intelligence

Tools: SQL Server | Power BI | Excel | GitHub
