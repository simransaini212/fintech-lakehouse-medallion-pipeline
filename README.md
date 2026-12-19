# FinTech User Onboarding & Transaction Lakehouse Pipeline

An end-to-end Medallion Architecture (Bronze, Silver, Gold) data engineering pipeline built in **Databricks** using **PySpark** and **Delta Lake** to process user profiles and FinTech lifecycle events (`signup`, `kyc_submitted`, `kyc_approved`, `first_deposit`, and `transaction_completed`).

## Architecture Overview
## Architecture Overview

| Layer | Unity Catalog Tables | Key Transformations & Business Logic |
| :--- | :--- | :--- |
| **Bronze (Raw)** | `bronze_users` (1,000 rows)<br>`bronze_events` (4,062 rows) | Raw ingestion of user profiles and FinTech lifecycle events into Delta format with ingestion timestamps. |
| **Silver (Cleaned)** | `silver_users` (1,000 rows)<br>`silver_events` (4,012 rows) | Primary key null checks, string normalization (`trim`, case standardization), deduplication of 50 duplicate `event_id` records, and domain-aware filtering (`amount >= 0` or `NULL`) to preserve non-monetary events. |
| **Gold (Curated)** | `gold_user_360_summary`<br>`gold_onboarding_funnel`<br>`gold_daily_revenue_kpis` | User-level GMV & tier segmentation (`High Value`, `Active`, `KYC Verified - No Deposit`, `Drop-off`), onboarding funnel conversion rates, and daily transaction/failure KPIs. |

## Key Data Engineering Highlights

* **Data Quality & Deduplication:** Identified and resolved 50 duplicate `event_id` records out of 4,062 raw events in the Silver layer using PySpark deduplication while preserving schema integrity.
* **Domain-Aware Filtering:** Prevented accidental data loss of zero-amount lifecycle events (`signup`, `kyc_submitted`, `kyc_approved`) by filtering strictly for negative amounts (`amount >= 0` or `NULL`) rather than `amount > 0`.
* **Business Modeling:** Engineered user-level feature aggregations (`High Value`, `Active`, `KYC Verified - No Deposit`, `Drop-off / Inactive`), funnel conversion metrics, and daily GMV/failure KPIs stored as ACID-compliant Delta tables in Unity Catalog (`workspace.fintech_db`).

## Tech Stack
* **Compute & Storage:** Databricks, Delta Lake, Unity Catalog
* **Processing:** PySpark (`pyspark.sql.functions`), Spark SQL
