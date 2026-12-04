# Subscription Data Cleaning Pipeline (6 'C' Framework)
This repository contains a professional SQL-based data cleaning pipeline developed in BigQuery. The project transforms raw, "messy" subscription data into a validated, analysis-ready dataset using the industry-standard 6 'C' Framework for data quality.

## 🚀 Project Overview
In many business environments, raw data is riddled with null values, inconsistent formatting, and logical contradictions. This script automates the identification and resolution of these issues to provide reliable metrics like Active Subscription Counts and Monthly Recurring Revenue (MRR).

## 🛠 The 6 'C' Framework Applied
The pipeline is structured into six distinct stages of data quality:

**Completeness**: Identifies missing values.
- Fills gaps in critical fields like payment_method with 'unknown' to avoid losing records during analysis.

**Consistency**: Standardises categorical data.
- Trims whitespace and standardizes casing (plan, country).
- Maps varying country aliases (e.g., 'UK', 'U.K.') to a single standard ('United Kingdom').
- Fixes spelling variations in status (e.g., 'canceled' vs 'cancelled').
  
**Correctness**: Validates numerical values.
- Ensures monthly_price is positive.
- Fixes common data entry errors where decimals were omitted (scaling prices > 100).
- Validates that start_date is not in the future.
  
**Conformity**: Enforces business rules. 
- Uses ROW_NUMBER() and PARTITION BY to deduplicate records, ensuring only the most recent version of a subscription_id is retained.
  
**Coherence**: Cross-references related columns to identify logical errors.
 - (e.g., an "active" subscription that has an end date, or a "paid" plan with a price of zero).

**Contextual** Relevance: Filters out non-business data.
 - Such as internal "test" accounts, to ensure the final report accurately reflects real customers.

## 📊 Key Deliverables
**subscriptions_clean Table**: A final, deduplicated, and formatted table ready for BI tools (Looker, Tableau, etc.).

**Business Payoff Query**: A summary of MRR and Active Subscriptions based only on high-quality ("OK") records.

**Billing Investigation List**: A generated report for the billing team to manually investigate logical contradictions flagged during the "Coherence" stage.

## 💻 Technical Implementation
**Dialect**: GoogleSQL (BigQuery)

**Key Features**: Common Table Expressions (CTEs), Window Functions (ROW_NUMBER), Regular Expressions, and Conditional Logic (CASE statements).

## 📂 Repository Structure
The full SQL script including the diagnostic queries and the final CREATE OR REPLACE TABLE statement.
<https://console.cloud.google.com/bigquery?ws=!1m7!1m6!12m5!1m3!1ssql-data-cleaning-516713!2seurope-west2!3s62eb1495-e8f4-4351-8ed3-2a747dce33c4!2e1>

## 📝 How to Use
1. Open the SQL script in your BigQuery Studio editor.
2. Update the project/dataset IDs (sql-data-cleaning-516713.subscriptions) to match your environment.
3. Run the script to generate the subscriptions_clean table and view the final business metrics.
