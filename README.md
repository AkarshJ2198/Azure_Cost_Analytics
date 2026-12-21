# Azure Cost Analytics

An end-to-end Azure cost analytics platform that ingests Azure Cost Management exports, transforms cost data using a Medallion architecture, validates data quality, and presents FinOps insights through a Databricks AI/BI dashboard.

## Architecture

```text
Azure Cost Management Export
            |
            v
Azure Data Lake Storage Gen2
  costanalysisdata/dailyexports
            |
            v
Azure Data Factory
  PL_AZURE_COST_ANALYTICS_MASTER
            |
            v
Azure Databricks (PySpark + Delta Lake)
  Bronze -> Silver -> Gold
            |
            +--> Audit and data-quality logs
            |
            v
Databricks SQL / AI/BI Dashboard
```

## Technology stack

- Azure Cost Management exports
- Azure Data Lake Storage Gen2
- Azure Data Factory
- Azure Databricks
- PySpark and Delta Lake
- Unity Catalog
- Databricks SQL and AI/BI Dashboards

## Data layers

| Layer | Purpose |
|---|---|
| Bronze | Raw CSV/Parquet ingestion, source-file lineage, record hashing and file-processing audit |
| Silver | Standardized cost records, cleansing, validation and rejected-record handling |
| Gold | Daily/monthly, service, subscription, resource-group and resource-level cost aggregates; cost anomaly results |
| Audit | Pipeline execution, file processing and data-quality results |

## Unity Catalog objects

Catalog: `azure_cost_analytics`

Schemas:

- `bronze`
- `silver`
- `gold`
- `audit`

Key tables include:

- `bronze.azure_cost_raw`
- `silver.azure_cost_cleaned`
- `silver.azure_cost_rejected`
- `gold.agg_daily_cost`
- `gold.agg_monthly_cost`
- `gold.agg_service_cost`
- `gold.agg_subscription_cost`
- `gold.agg_resource_group_cost`
- `gold.agg_resource_cost`
- `gold.agg_cost_anomaly`
- `audit.file_processing_audit`
- `audit.pipeline_execution_log`
- `audit.data_quality_log`

## ADF orchestration

Master pipeline: `PL_AZURE_COST_ANALYTICS_MASTER`

Notebook execution sequence:

1. `NB_01_COST_BRONZE_INGESTION`
2. `NB_02_COST_SILVER_TRANSFORMATION`
3. `NB_03_COST_GOLD_AGGREGATION`
4. `NB_04_COST_DATA_QUALITY`

The pipeline checks that the export folder exists before starting ingestion. The Bronze notebook recursively discovers supported CSV and Parquet files.

## Dashboard

The Databricks AI/BI dashboard provides:

- Executive cost summary
- Daily and monthly cost trends
- Service-wise expenditure
- Subscription-wise expenditure
- Resource-group and resource-level cost analysis
- Cost anomaly monitoring

**Currency handling:** Cost aggregations should retain billing currency as a grouping dimension. Do not add amounts across different currencies without an explicit currency-conversion process.

## Repository structure

The repository is intended to evolve into the following structure:

```text
Azure_Cost_Analytics/
├── README.md
├── adf/
│   ├── pipelines/
│   └── linked-services/       # sanitized templates only
├── databricks/
│   ├── notebooks/
│   │   ├── NB_01_COST_BRONZE_INGESTION.py
│   │   ├── NB_02_COST_SILVER_TRANSFORMATION.py
│   │   ├── NB_03_COST_GOLD_AGGREGATION.py
│   │   └── NB_04_COST_DATA_QUALITY.py
│   └── sql/
│       ├── create_schemas_and_tables.sql
│       └── validation_queries.sql
├── dashboards/
│   └── azure-cost-analytics-dashboard.md
├── docs/
│   └── architecture.md
└── .gitignore
```

## Configuration and security

Do not commit access tokens, passwords, connection strings, client secrets, private keys, storage account keys, SAS tokens, or production environment-specific credentials.

Use Azure Key Vault or the relevant secret-management integration for runtime secrets. Publish sanitized configuration templates and document required parameters separately.

## Getting started

1. Configure the Azure Cost Management export to ADLS Gen2.
2. Configure Unity Catalog storage credentials and external locations.
3. Create the `azure_cost_analytics` catalog and required schemas/tables.
4. Configure ADF linked services and notebook activities.
5. Set notebook parameters for the target environment.
6. Run the master pipeline and validate Bronze, Silver, Gold and audit outputs.
7. Connect Databricks SQL / AI/BI dashboards to the Gold layer.

## Project status

Initial repository setup. Add sanitized ADF definitions, Databricks notebooks, SQL scripts, dashboard documentation and deployment instructions as they are prepared.
