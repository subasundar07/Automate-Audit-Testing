# Automated Audit Testing – Accounts Payable

### Identifying Financial Anomalies, Duplicate Transactions, and Payment Irregularities Using Python, SQL, and Power BI

## 📌 Project Overview

This project focuses on automating Accounts Payable (AP) audit procedures for a fictional manufacturing company, ABC Manufacturing Pvt Ltd.

The objective is to identify financial irregularities, duplicate invoices, missing records, unauthorized payments, inactive vendor transactions, and invoice-payment mismatches using Python, PostgreSQL, and SQL.

The project demonstrates how data analytics and automated audit testing can improve financial data accuracy, strengthen internal controls, and support better financial decision-making.

## 🎯 Business Problem

ABC Manufacturing Pvt Ltd processes thousands of vendor invoices and payments.

Manually reviewing every transaction is time-consuming and can make it difficult to identify duplicate invoices, incorrect payment amounts, missing records, and unauthorized transactions.

The company needs an automated audit testing solution to examine financial transactions, identify exceptions, and highlight potential risks.

## 🎯 Project Objectives

- Automate Accounts Payable audit procedures.
- Identify duplicate invoice numbers and payment references.
- Detect missing and inconsistent financial records.
- Identify invoice and payment amount mismatches.
- Detect transactions associated with inactive vendors.
- Identify missing approval information and unauthorized payments.
- Quantify potential financial exposure.
- Generate audit findings and business reports.
- Develop dashboards for monitoring audit exceptions.

## 📂 Dataset Information

The project uses synthetically generated datasets representing an Accounts Payable business environment.

**Business Scenario:** ABC Manufacturing Pvt Ltd

**Database:** PostgreSQL

**Dataset Components:**

| Dataset | Records | Columns |
|---|---:|---:|
| Vendors | 500 | 4 |
| Invoices | 10,000 | 5 |
| Payments | 10,000 | 5 |
| Approvals | 10,000 | 5 |

### Dataset Descriptions

**1. Vendors**

Contains vendor registration and status information.

- Vendor_ID
- Vendor_Name
- Vendor_Status
- Registration_Date

**2. Invoices**

Contains invoice transaction details.

- Invoice_ID
- Vendor_ID
- Invoice_Number
- Invoice_Date
- Invoice_Amount

**3. Payments**

Contains payment transaction information.

- Payment_ID
- Invoice_ID
- Payment_Date
- Paid_Amount
- Payment_Method

**4. Approvals**

Contains invoice approval information.

- Approval_ID
- Invoice_ID
- Approved_By
- Approval_Status
- Approval_Date

## 🛠️ Tools & Technologies

- **Python:** Data generation, data cleaning, and validation.
- **Pandas:** Data manipulation and preprocessing.
- **PostgreSQL:** Relational database management.
- **SQL:** Audit testing, data validation, joins, aggregations, and exception detection.
- **Excel:** Audit reporting and financial summaries.
- **Power BI:** Interactive audit dashboards and visualization.
- **Jupyter Notebook:** Development and analysis environment.

## 🔄 Project Workflow

### 1. Data Generation

Created four synthetic datasets using Python:

- Vendors
- Invoices
- Payments
- Approvals

Introduced controlled data anomalies to simulate real-world financial audit scenarios, including duplicate invoice numbers, missing values, payment mismatches, and invalid invoice references.

### 2. Data Cleaning & Preparation

Used Python and Pandas to inspect and prepare the datasets.

Performed:

- Missing value identification.
- Duplicate record inspection.
- Data type validation.
- Column consistency checks.
- Data quality assessment.

**Initial data quality findings:**

- 30 missing values identified in the Invoice_Amount column.
- 100 missing values identified in the Approval Invoice_ID column.

### 3. PostgreSQL Database Integration

Imported the datasets into PostgreSQL and organized them into relational tables.

Database tables:

- vendors
- invoices
- payments
- approvals

Used SQL queries to retrieve, join, validate, and analyze financial transaction records.

### 4. Automated SQL Audit Testing

Designed SQL-based audit procedures to identify potential financial irregularities.

**Duplicate Invoice Testing**

Identify repeated invoice numbers and potential duplicate vendor billing.

**Duplicate Payment Reference Testing**

Identify repeated invoice references in payment records.

**Invoice and Payment Mismatch Testing**

Compare invoice amounts with corresponding paid amounts to identify discrepancies.

**Inactive Vendor Testing**

Identify transactions associated with inactive vendors.

**Missing Data Testing**

Identify incomplete invoice, payment, and approval information.

**Approval Validation Testing**

Identify invoices with missing approvals or approval statuses that require further review.

**Orphan Record Testing**

Identify payment or approval records that do not have corresponding valid invoice references.

### 5. Audit Exception Analysis

Organize identified exceptions into meaningful audit categories.

- Duplicate transactions
- Missing financial information
- Payment discrepancies
- Invalid references
- Vendor-related exceptions
- Approval-related exceptions

The objective is to make audit exceptions easier to investigate and prioritize.

### 6. Financial Risk Assessment

Analyze the financial impact of identified exceptions.

- Calculate invoice and payment discrepancies.
- Summarize potentially duplicated invoice amounts.
- Identify transactions requiring additional verification.
- Highlight potential financial exposure.

Financial exposure should be calculated from validated exception records to avoid double-counting.

### 7. Excel Reporting

Prepare structured audit reports using Excel.

Include:

- Audit exception summaries.
- Duplicate transaction reports.
- Missing data reports.
- Invoice-payment discrepancy reports.
- Vendor-related exception summaries.

### 8. Power BI Dashboard

Develop an interactive Accounts Payable Audit Dashboard to monitor audit results.

**Proposed dashboard KPIs:**

- Total invoices reviewed.
- Total payments reviewed.
- Duplicate invoices identified.
- Payment mismatches.
- Missing approval records.
- Inactive vendor transactions.
- Total flagged financial amount.

**Suggested visualizations:**

- Audit exception distribution.
- Vendor-wise exception analysis.
- Invoice and payment discrepancy analysis.
- Approval status analysis.
- Financial exposure summary.

## 💡 Key Business Insights

The audit testing process is designed to help identify:

- Potential duplicate vendor invoices.
- Missing or incomplete financial records.
- Differences between invoiced and paid amounts.
- Transactions requiring vendor status verification.
- Missing approval documentation.
- Invalid invoice references across financial tables.

Actual findings and exception counts will be documented after completing and validating all SQL audit tests.

## 📈 Business Recommendations

Based on validated audit findings, the following controls can help improve Accounts Payable operations:

1. Implement duplicate invoice validation before payment processing.
2. Introduce automated invoice and payment amount reconciliation.
3. Maintain updated vendor registration and status records.
4. Enforce approval verification before releasing payments.
5. Validate invoice references across related financial tables.
6. Establish periodic automated audit checks.
7. Monitor financial exceptions through centralized dashboards.

## ⚠️ Project Scope & Limitations

- The datasets are synthetically generated for demonstration and testing purposes.
- Identified exceptions represent simulated audit scenarios, not confirmed fraud.
- Flagged transactions require further investigation before being classified as actual financial errors.
- Financial exposure calculations must be validated against the underlying transactions.
- This project demonstrates analytical audit testing and does not replace a formal financial audit.

## 📁 Project Structure

```text
Automated-Audit-Testing/
│
├── Dataset/
│   ├── vendors.csv
│   ├── invoices.csv
│   ├── payments.csv
│   └── approvals.csv
│
├── Notebooks/
│   ├── 1_Data_Generation.ipynb
│   ├── 2_Data_Cleaning.ipynb
│   └── 3_Data_Validation.ipynb
│
├── SQL/
│   ├── 1_Table_Creation.sql
│   ├── 2_Data_Validation.sql
│   ├── 3_Duplicate_Invoice_Test.sql
│   ├── 4_Payment_Mismatch_Test.sql
│   ├── 5_Vendor_Audit.sql
│   └── 6_Approval_Audit.sql
│
├── Reports/
│   ├── Audit_Exception_Report.xlsx
│   └── Financial_Risk_Summary.xlsx
│
├── Dashboard/
│   └── Accounts_Payable_Audit.pbix
│
├── Images/
│   └── audit_dashboard.png
│
└── README.md
```

*Update the folder names and filenames to match the actual files uploaded to GitHub.*

## 🚀 Future Enhancements

- Automate scheduled audit testing.
- Develop exception alerts for high-risk transactions.
- Implement additional vendor risk analysis.
- Build automated financial reconciliation workflows.
- Integrate real-time audit monitoring.

## 🏁 Conclusion

This project demonstrates how Python, PostgreSQL, SQL, Excel, and Power BI can be combined to build an automated Accounts Payable audit testing solution.

By identifying duplicate transactions, missing information, payment discrepancies, and approval-related exceptions, the solution helps improve financial data quality, strengthen internal controls, and support more efficient audit processes.

The project showcases the practical application of data analytics in financial operations and business risk monitoring.
