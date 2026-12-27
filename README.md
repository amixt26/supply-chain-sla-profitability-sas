# Supply Chain SLA & Profitability Analytics (SAS)

An end-to-end supply chain analytics project built in **SAS Studio** and **SAS Visual Analytics** on the DataCo Smart Supply Chain dataset (2015–2018). The project cleans and prepares raw order records, diagnoses why fulfillment delays and discounting compress margins, and models a 6-month What-If profit scenario to support operational decisions.

## Project Context & Business Problem

Global multi-channel retail operations have to balance fast delivery commitments with unit-level profitability. Even when order volume is steady, operational friction—missed delivery windows, steep discounts on high-ticket items, and extreme loss-making accounts—can quietly erode net earnings.

This repository captures the full workflow from raw ingestion to executive reporting:
- Standardizing messy order, customer, and geographic records in **SAS Studio**
- Resolving visualization and mapping issues (truncated delivery labels and Spanish country names) for reliable global reporting
- Building interactive diagnostic views across markets, departments, categories, and customers in **SAS Visual Analytics**
- Testing operational levers (discount guardrails and SLA remediation) through **What-If forecasting**

## Architecture & Workflow

```text
Raw Order Data (CASUSER.SUPPLY_CHAIN_DATASET)
   │
   ▼
[SAS Studio — 3-Step Preparation Flow]
   ├─ Node 1: Handle missing customer names & standardize country labels
   ├─ Node 2: Engineer delay days, delivery bands, loss flags & profit margins
   └─ Node 3: Drop sensitive/unused columns & filter out canceled or fraud orders
   │
   ▼
Analysis-Ready Table (CASUSER.SUPPLYDATA_FINAL)
   │
   ▼
[SAS Visual Analytics — DataCo_Global_Report]
   ├─ Report-level calculated fields, Spanish → English country mapping & label grouping
   ├─ Interactive dashboards (KPIs, maps, trends, departments, categories, customers)
   └─ 6-Month What-If Profit Forecast
