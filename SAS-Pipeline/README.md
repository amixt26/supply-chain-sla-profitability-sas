# SAS Pipeline & Report Export

This folder contains the data-preparation script and the exported visual report definition for **Supply Chain SLA & Profitability Analytics (SAS)**.

## Contents
- `sas_flow_program.sas` — 3-node SAS Studio ETL script that cleans the raw order dataset, engineers delivery and profitability features, removes sensitive/unused columns, and filters out canceled and suspected-fraud orders.
- `DataCo_Global_Report.xml` — Exported SAS Visual Analytics report definition (`bird-4.62.0`) built on top of `CASUSER.SUPPLYDATA_FINAL`.

## How to Open `DataCo_Global_Report.xml` in SAS Visual Analytics
The XML file is a **report definition export**, not a standalone runnable script. To inspect or run it interactively:

1. **Prepare the underlying table:** Load the source DataCo dataset into CAS (`CASUSER.SUPPLY_CHAIN_DATASET`) and run `sas_flow_program.sas` in **SAS Studio** to produce `CASUSER.SUPPLYDATA_FINAL`.
2. **Import the report:** Open **SAS Visual Analytics** (or SAS Viya), go to the report menu/actions, and import `DataCo_Global_Report.xml`.
3. **Reconnect the data source:** If prompted, map the report's `SUPPLYDATA_FINAL` data source reference (`ds7`) to your active CAS library/table.
4. **Verify geo & label mappings:** The report uses OpenStreetMap for country plotting (`Order State Name`) and custom grouping (`gr3691`) to expand truncated delivery labels.

## Data Hygiene & Audit Note
- **PII & unused columns removed:** Node 3 of `sas_flow_program.sas` explicitly drops nine fields (`Customer Email`, `Customer Password`, `Product Description`, `Product Image`, `Customer Street`, `Customer Zipcode`, `Order Zipcode`, `Order Item Cardprod Id`, and `Product Status`) before the analysis table is used for reporting.
- **Excluded records:** Orders with status `CANCELED` or `SUSPECTED_FRAUD` are filtered out during preparation.
- **KPI & row-count reconciliation:** Exact figures, summary tables, and forecast confidence intervals are documented in the PDFs under `../Presentation/`.
