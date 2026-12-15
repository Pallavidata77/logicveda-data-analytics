# Proposed Design Document: HarvestIQ Phase 1 — Saurashtra Kapas Data Analytics

Client: Saurashtra Cotton Ginning and Pressing Pvt. Ltd. (Gondal, Rajkot)

Contact: Hetal Patel, Finance Head

Release Target: Phase 1 (v1.0.0)

Status: Proposed Design — Pending Client Approval

Date Sent to client:15/12/2026

## 1. Proposed Scope & FirstSlice Gate

This document describes the phase 1(v1.0.0) data pipeline & market analytics plan that I’m proposing to implement at ‘Saurashtra Cotton Gining And Pressing Pvt.Ltd’. We’ll analyse the 12-monthly-purchase-files(SCGP_kapas_purchases_Dec25_Nov26.zip), compare their values with the daily Rajkot-APMC-market-price, etc…

We’ve only inspected the first monthly slice (SCGP_kapas_2026_01.csv) till now, just trying to get a feel for the schema. Please approve this initial design by writing back before we proceed further — I’ll be holding off on implementing everything else right now until then. Also note that forecasting is outside the scope for phase-1, but will come into play in release-2.0.

## 2. Proposed Dataflow

Input Files to Ingest:

Data Sources:

- Twelve monthly Purchase CSVs from SCGP_kapas_purchases_Dec25_Nov26.zip (same format as SCGP_kapas_2026_01.csv – see below)
    - Columns:
        - TXN_NO | TXN_DATE | TYPE | PARTY_CODE | PARTY_NAME | MOBILE | VILLAGE | VARIETY | GRADE | QTY | UNIT | RATE | AMOUNT | MARKET | PAY_DATE | REMARKS | MOISTURE | DEDUCTION_KG

- Client Business Requirements document [PDF]
(SaurashtraGinBRDv1.0.pdf), and report templates (SaurashtraGin_report_formats.pdf)

- Daily Public Price & Arrivals Data for Rajkot APMC during same period, from sources such as Agmarknet/data.gov.in.
We will log where we obtained them and on what day (and if there were any days they didn’t have data for a particular market). We will NOT do manual edits to this data.

## Planned Cleaning & Standardization Steps:

Standardise mixed date formats e.g., ‘1-Jan26’, ‘2026-01-21’ to one ISO date format e.g., YYYY-MM-DD.


Convert Mixed Quantity Units - Kg / Man (1Man = 20kg) to uniform weight & rate basis


Retain code-based farmer identifiers (PARTY_CODE), strip out personal identifiers (PARTY_NAME, MOBILE) ensuring that no PII gets introduced into analytic tables, logs and repository.

Validate and parse input for MOISTURE and DEDUCTION_KG fields (handle entries like “High” or “1%”) and place duplicates/invalid/test records into a quarantine table with code and reasons.
Ensure that total_input == sum(clean_loaded+quarantined)

Join validated purchase lot data against same day grade price for Rajkot APMC benchmark.

Planned Output Tables:

Parquet file queries with DuckDB - separate out raw / quarantined record vs clean analytical dimesion / fact tables as well as create weekly / monthly summary tables for the streamlit dashboard, findings report (up to six pages) & data quality note

## 3. Planned Tables

 Raw & Quarantine Layer (stored locally outside Git; zero PII in logs or outputs):

Data Source Names
 Raw_kapas_purchases – 100% of raw data rows without modification including source file name & load time stamp.
 Raw_apmc_prices – Daily rajkot apmc prices & arrivals without modification including source metadata & ‘missingday’ audit logs 
 Quarantined_records - Data rows quarantined for various reasons during data validation including duplicates, tests, bad data formats / numbers, etc., along w/reason codes & recons
Clean Warehouse Layer (Built as DuckDB over parquet files using documented sql)

Calendar dimensions (day/week/month/season)
Standardized kapas variety/grade lookup table
Anonymized farmer reference(PARTY_CODE/VILLAGE), exclude PARTY_NAME/MOBILE

dim_apmc_calendar_audit : Trading Days, Missing Rajkot APMC Dates & Fetch Timestamps 

fact_kapas_purchases : Validated Purchase Transactions (TXN_NO, Standardized Dates, Unified Weights/Rates, Moisture Readings, Deductions, Net Weight, Amount, Payment Delay, APMC Benchmark Comparisons) 

fact_apmc_daily : Daily Rajkot APMC Benchmark Rates & Arrivals By Variety & Grade

agg_weekly_price_comparison - weekly rollups that compare the price of buying at factories with Rajkot APMC’s & calculate total rupee variances

## 4. Planned Measures

Each metric here will be defined just once in this metrics layer but re-used over many SQL queries, reports, and dashboard.

Standard Moisture Deduction - 8%. We'll apply a weight deduction of 1% to every full percentage point that a shipment has above 8%, then compare it against the same day's same-grade rajkot apmc price (we'll clarify all those pesky edge case rules around rounding with hetal patel + brd)

Normalized Price Per 20kg Man And Market Spread. Let's calculate the effective price we've actually paid per 20kg 'man' based on that standard moisture adjustment, and compare that against the same-day rajkot apmc prices for that grade. We're interested in how much more/less we pay than the market (per man), as well as what that means overall for the cost we've incurred.

Calculate additional BRD operational measures (margins, payment delays (PAY DATE- TXN DATE) etc.)

Calculate all client specific metrics as specified in SaurashtraGinBRDv1.0.pdf (moisture deductions /rejections/holdings/stock/ storage return/ net realisation etc.)

## 5. Planned Validation & Quality Checks

Schema & Column Checks (pandera)
- Run automated checks at each pipeline execution step to ensure correct data types,
required / nonnull fields, valid date range, nonnegative quantity/rate/amount,
valid moisture/deduction format, etc.
- Quarantine / detect duplicates and test rows and label them appropriately
- Ensure total_input_rows = clean_loaded_rows + quarantined_rows for all files

Market Data & Privacy Checks
- Record Agmarknet/APMC trading day where data was missing from source file without manual editing of sources
- Verify no personal data (e.g., PARTY_NAME, MOBILE or anything else considered “PII”) appears anywhere including code/logs/output/Git repo
