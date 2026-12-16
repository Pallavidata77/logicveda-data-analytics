# Proposed Design Document: HarvestIQ Phase 1 — Saurashtra Kapas Data Analytics

Client: Saurashtra Cotton Ginning and Pressing Pvt. Ltd. (Gondal, Rajkot)

Contact: Hetal Patel, Finance Head

Release Target: Phase 1 (v1.0.0)

Status: Proposed Design — Pending Client Approval

Date Sent to client:15/12/2026

## 1. Proposed Scope & FirstSlice Gate

This document describes the phase 1(v1.0.0) data pipeline & market analytics plan that I’m proposing to implement at ‘Saurashtra Cotton Gining And Pressing Pvt.Ltd’. We’ll analyse the 12-monthly-purchase-files(SCGP_kapas_purchases_Dec25_Nov26.zip), compare them against daily Gondal APMC and Rajkot APMC market prices based on purchase location.

We’ve only inspected the first monthly slice (SCGP_kapas_2026_01.csv) to understand the schema. Please approve this initial design by writing back before we proceed further  we will be holding off on implementing everything else right now until then. Also note that forecasting is outside the scope for phase-1, but will come into play in release-2.0.

## 2. Proposed Dataflow

Input Files to Ingest:

Data Sources:

- Twelve monthly Purchase CSVs from SCGP_kapas_purchases_Dec25_Nov26.zip (same format as SCGP_kapas_2026_01.csv – see below)
    - Columns:
        - TXN_NO | TXN_DATE | TYPE | PARTY_CODE | PARTY_NAME | MOBILE | VILLAGE | VARIETY | GRADE | QTY | UNIT | RATE | AMOUNT | MARKET | PAY_DATE | REMARKS | MOISTURE | DEDUCTION_KG

- Client Business Requirements document [PDF]
(SaurashtraGinBRDv1.0.pdf), and report templates (SaurashtraGin_report_formats.pdf)

- Public daily Gondal APMC and Rajkot APMC prices and arrivals from Agmarknet/data.gov.in. covering the 12-month period 
We will log where we obtained them and on what day (and if there were any days they didn’t have data for a particular market). We will NOT do manual edits to this data.

## Planned Cleaning & Standardization Steps:

Standardise mixed date formats e.g., ‘1-Jan26’, ‘2026-01-21’ to one ISO date format e.g., YYYY-MM-DD.
Convert Mixed Quantity Units - Kg / Man (1Man = 20kg) to uniform weight & rate basis
Retain code-based farmer identifiers (PARTY_CODE), strip out personal identifiers (PARTY_NAME, MOBILE) ensuring that no PII gets introduced into analytic tables, logs and repository.
**Moisture & Deduction Parsing:**
Convert `MOISTURE = "High"` to 12% and set an explicit data-quality flag on the row. Convert percentage entries in `DEDUCTION_KG` (such as `"1%"`) into **1% of transaction weight** in kg.
**Quarantine & Row Reconciliation:** Isolate unresolved, incomplete, duplicate, or test records into a quarantine table with explicit reason codes until details are confirmed, reconciling total_input_rows == clean_loaded_rows + quarantined_rows per file.
**Location-Based APMC Benchmark Join:** 
Join Gondal yard purchases to same-day, same-grade Gondal APMC prices, and Gate purchases to same-day, same-grade Rajkot APMC prices.
 **Planned Output Tables:**
 Parquet files queried via DuckDB, separating raw/quarantined records from clean warehouse dimension/fact tables and weekly/monthly summary tables powering the Streamlit dashboard, findings report (up to 6 pages), populated report templates, and data quality note.
Planned Output Tables:

Parquet file queries with DuckDB - separate out raw / quarantined record vs clean analytical dimesion / fact tables as well as create weekly / monthly summary tables for the streamlit dashboard, findings report (up to six pages) & data quality note

## 3. Planned Tables
Raw & Quarantine Layer (stored locally outside Git; zero PII in logs or outputs):

Data Source Names
 Raw_kapas_purchases – 100% of raw data rows without modification including source file name & load time stamp.
 Raw_APMC_prices – Daily Gondal APMC, Rajkot APMC prices & arrivals without modification including source metadata & ‘missingday’ audit logs 
 Quarantined_records - Data rows quarantined for various reasons during data validation including duplicates, tests, bad data formats / numbers, etc., along w/reason codes & recons
Clean Warehouse Layer (Built as DuckDB over parquet files using documented sql)

Calendar dimensions (day/week/month/season)
Standardized kapas variety/grade lookup table
Anonymized farmer reference(PARTY_CODE/VILLAGE), exclude PARTY_NAME/MOBILE

dim_APMC_calendar_audit : Trading Days, Missing Gondal APMC and Rajkot APMC Dates & Fetch Timestamps 

fact_kapas_purchases : Validated Purchase Transactions (TXN_NO, Standardized Dates, Unified Weights/Rates, Moisture Readings, Deductions, Net Weight, Amount, Payment Delay, APMC Benchmark Comparisons) 
fact_kapas_purchases: Validated purchase transactions (TXN_NO, standardized dates, unified weights/rates, moisture readings, imputed-moisture flag, weight deductions, net weight, amount, separate 1% broker commission, calendar-day payment delay, matched APMC market, and benchmark comparisons).
agg_weekly_price_comparison - weekly rollups that compare the price of buying at factories with Rajkot APMC’s,Gondal APMC's & calculate total rupee variances

## 4. Planned Measures

Each metric here will be defined just once in this metrics layer but re-used over many SQL queries, reports, and dashboard.

8% Standard Moisture Deduction: Apply a 1% weight reduction for each full percentage point of moisture above 8% before comparing against the matched same-day, same-grade APMC price (using 12% for "High" moisture rows, with those rows flagged).
Normalized Price per 20 kg Man & Market Spread: Calculate the effective price paid per 20 kg man on an 8% moisture-adjusted basis and compare it against the same-day Gondal APMC rate (for Gondal yard purchases) or Rajkot APMC rate (for Gate purchases) for the same grade, tracking per-man spread and total cost impact.
Broker Commission (1% Separate): Compare broker purchases against the APMC benchmark on the same base price basis as direct purchases, while tracking the 1% broker commission as a separate cost component on top of the purchase price (excluded from the per-man kapas rate).
Payment Delay & BRD Operational Measures:Calculate payment delays (PAY_DATE minus TXN_DATE) in calendar days, alongside margins and client-specific measures defined in SaurashtraGin-BRD-v1.0.pdf (moisture deductions, rejections, holding stock, storage return, and net realisation).
Calculate all client specific metrics as specified in SaurashtraGinBRDv1.0.pdf (moisture deductions /rejections/holdings/stock/ storage return/ net realisation etc.)

## 5. Planned Validation & Quality Checks

Schema & Column Checks (pandera)
 Run automated checks at each pipeline execution step to ensure correct data types,
required / non_null fields, valid date range, nonnegative quantity/rate/amount,
valid moisture/deduction format, etc.
 Quarantine / detect duplicates and test rows and label them appropriately
 Ensure total_input_rows = clean_loaded_rows + quarantined_rows for all files

Market Data & Privacy Checks
 Record Agmarknet/APMC trading day where data was missing from source file without manual editing of sources
 Verify no personal data (e.g., PARTY_NAME, MOBILE or anything else considered “PII”) appears anywhere including code/logs/output/Git repo
Decision Log (decision_log.md): Maintain an explicit log documenting all interim assumptions and proposed mappings—including Gondal vs. Rajkot APMC routing, 1% separate broker commission, "High" = 12% flagged moisture, "1%" weight deduction, Kapas Kharidi/Purchase inclusion (excluding sales), calendar-day payment delay calculation, quarantined pending records, and proposed variety/grade mappings for client confirmation.


##Work Division
|Area                 |    Owner |
------------------------------------
|Loding and validation | Pranita  |
|Market Data | Pallavi|
|Dashboard | Iddrisu |
