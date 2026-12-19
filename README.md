# FinTech User Onboarding & Transaction Lakehouse Pipeline

An end-to-end Medallion Architecture (Bronze, Silver, Gold) data engineering pipeline built in **Databricks** using **PySpark** and **Delta Lake** to process user profiles and FinTech lifecycle events (`signup`, `kyc_submitted`, `kyc_approved`, `first_deposit`, and `transaction_completed`).

## Architecture Overview
Raw Data (Users & Events)
│
▼
┌─────────────────────┐
│   BRONZE LAYER      │  Raw ingestion into Unity Catalog Delta Tables
│  - bronze_users     │  (1,000 user records)
│  - bronze_events    │  (4,062 raw lifecycle events)
└─────────┬───────────┘
│
▼
┌─────────────────────┐
│   SILVER LAYER      │  Data Quality, Deduplication & Standardization
│  - silver_users     │  - Primary key null checks & string normalization
│  - silver_events    │  - Removed 50 duplicate event_id records (4,012 clean)
│                     │  - Filtered invalid negative amounts while preserving
│                     │    non-monetary lifecycle events
└─────────┬───────────┘
│
▼
┌─────────────────────┐
│    GOLD LAYER       │  Business Aggregations & Analytics-Ready Tables
│  - gold_user_360    │  - User-level GMV, transaction counts & tier segmentation
│  - gold_funnel      │  - Onboarding funnel conversion metrics
│  - gold_daily_kpis  │  - Daily transaction volume, GMV & failure rate tracking
└─────────────────────┘


## Key Data Engineering Highlights

* **Data Quality & Deduplication:** Identified and resolved 50 duplicate `event_id` records out of 4,062 raw events in the Silver layer using PySpark deduplication while preserving schema integrity.
* **Domain-Aware Filtering:** Prevented accidental data loss of zero-amount lifecycle events (`signup`, `kyc_submitted`, `kyc_approved`) by filtering strictly for negative amounts (`amount >= 0` or `NULL`) rather than `amount > 0`.
* **Business Modeling:** Engineered user-level feature aggregations (`High Value`, `Active`, `KYC Verified - No Deposit`, `Drop-off / Inactive`), funnel conversion metrics, and daily GMV/failure KPIs stored as ACID-compliant Delta tables in Unity Catalog (`workspace.fintech_db`).

## Tech Stack
* **Compute & Storage:** Databricks, Delta Lake, Unity Catalog
* **Processing:** PySpark (`pyspark.sql.functions`), Spark SQL
