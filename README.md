# Azure Retail Data Pipeline (ADF + ADLS Gen2 + Databricks + Power BI)

An end-to-end Azure data engineering project implementing a **Medallion Architecture (Bronze → Silver → Gold)** for retail analytics. Operational retail data from **Azure SQL Database** and customer records from a **GitHub-hosted JSON API** are ingested with **Azure Data Factory (ADF)** into **Azure Data Lake Storage Gen2 (ADLS Gen2)**, cleansed, enriched, and aggregated into **Delta Lake** tables using **Azure Databricks (PySpark)**, and visualized in **Power BI**.

![Retail Sales Analytics Dashboard](screenshots/05_powerbi_reporting/05_powerbi_retail_sales_dashboard.png)

---

## Architecture

```mermaid
flowchart LR
    subgraph Sources["Data Sources"]
        SQL["Azure SQL Database<br/>(retaildb: products, stores, transactions)"]
        API["GitHub Raw JSON<br/>(customers.json)"]
    end

    subgraph Ingestion["Orchestration & Ingestion"]
        ADF["Azure Data Factory<br/>(pl_bronze_ingestion &<br/>pl_retail_medallion_orchestration)"]
    end

    subgraph Lake["ADLS Gen2 (stretailproject1 / retail)"]
        B["Bronze Layer<br/>Parquet (Snappy) + JSON"]
        S["Silver Layer<br/>Cleansed & Enriched Delta"]
        G["Gold Layer<br/>Business Aggregate Delta"]
    end

    subgraph Compute["Azure Databricks (PySpark)"]
        DB1["01_bronze_to_silver.ipynb"]
        DB2["02_silver_to_gold.ipynb"]
    end

    subgraph BI["Analytics & BI"]
        PBI["Power BI<br/>(SM_Retail_Project & BI_Retail_Project)"]
    end

    SQL --> ADF
    API --> ADF
    ADF --> B
    B --> DB1 --> S
    S --> DB2 --> G
    G --> PBI
    ADF -. "Triggers Notebooks" .-> DB1
    ADF -. "Triggers Notebooks" .-> DB2
```

---

## Repository Structure

```text
.
├── README.md                               # Project documentation & setup guide
├── .gitignore
├── adf/                                    # Exported Azure Data Factory ARM templates
│   ├── ARMTemplateForFactory.json          # Full ADF pipeline, dataset & linked service definitions
│   ├── ARMTemplateParametersForFactory.json
│   ├── factory/
│   │   ├── adf-retail-project1912_ARMTemplateForFactory.json
│   │   └── adf-retail-project1912_ARMTemplateParametersForFactory.json
│   └── linkedTemplates/
│       ├── ArmTemplate_0.json
│       ├── ArmTemplate_master.json
│       └── ArmTemplateParameters_master.json
├── data/
│   └── customers.json                      # Source customer dataset (50 customer records)
├── notebooks/                              # Azure Databricks PySpark notebooks
│   ├── 00_config.ipynb                     # ADLS Gen2 Key Vault auth & path configuration
│   ├── 01_bronze_to_silver.ipynb           # Bronze -> Silver cleaning, DQ checks & enrichment
│   └── 02_silver_to_gold.ipynb             # Silver -> Gold aggregations, validation & table registration
├── powerbi/                                # Power BI semantic model & report artifacts
│   ├── SM_Retail_Project.pbix              # Semantic model connected to Databricks Gold tables
│   └── BI_Retail_Project.pbix              # Thin report connected to SM_Retail_Project
└── screenshots/                            # Chronological build & verification screenshots (59 images)
    ├── README.md                           # Visual index of all screenshots by phase
    ├── 01_azure_setup/
    ├── 02_adf_bronze_ingestion/
    ├── 03_databricks_medallion/
    ├── 04_adf_orchestration/
    └── 05_powerbi_reporting/
```

---

## Azure Infrastructure Summary

All resources were provisioned inside the `rg-retail-project` resource group:

| Service | Resource Name | Purpose |
| :--- | :--- | :--- |
| **Azure SQL Server / DB** | `sql-retail-project19` / `retaildb` | Source OLTP tables (`dbo.products`, `dbo.stores`, `dbo.transactions`) |
| **ADLS Gen2 Storage** | `stretailproject1` (container: `retail`) | Hierarchical namespace lakehouse with `bronze/`, `silver/`, and `gold/` folders |
| **Azure Data Factory** | `adf-retail-project1912` | Bronze data ingestion and end-to-end medallion pipeline orchestration |
| **Azure Key Vault** | `kv-retail-project1912` | Securely stores ADLS access key (`adls-key`) |
| **Azure Databricks** | `adb-retail-project` (`retail-project-cluster`) | PySpark processing (`18 LTS`, Photon acceleration, Single node `Standard_D4ds_v4`) |
| **Power BI / Fabric** | `SM_Retail_Project` & `BI_Retail_Project` | Semantic model and interactive retail analytics report |

---

## Pipeline Implementation Details

### 1. Source Systems & Azure Setup
- **Azure SQL Database (`retaildb`)**:
  - `dbo.products` — `10` rows (`product_id`, `product_name`, `category`, `price`)
  - `dbo.stores` — `5` rows (`store_id`, `store_name`, `location`)
  - `dbo.transactions` — `30` rows (`transaction_id`, `customer_id`, `product_id`, `store_id`, `quantity`, `transaction_date`)
- **GitHub Raw JSON (`data/customers.json`)**:
  - `50` customer records (`customer_id` 101–150, `first_name`, `last_name`, `email`, `phone`, `city`, `registration_date`).
- **ADLS Gen2 (`stretailproject1`)**:
  - Container `retail` initialized with `bronze/`, `silver/`, and `gold/` directories.

### 2. Bronze Layer — Raw Ingestion (`pl_bronze_ingestion`)
Configured in **Azure Data Factory** (`adf/ARMTemplateForFactory.json`):
- **Linked Services**:
  - `ls_azuresql`: Connects to `sql-retail-project19.database.windows.net` / `retaildb`
  - `ls_adls`: Connects to `https://stretailproject1.dfs.core.windows.net/`
  - `ls_http_github`: Connects to `https://raw.githubusercontent.com/`
- **Parameterized & File Datasets**:
  - `ds_sql_table`: Parameterized (`table_name`) targeting `dbo.@dataset().table_name`
  - `ds_parquet_bronze`: Parameterized (`folder_name`, `file_name`) writing Snappy-compressed Parquet to `retail/bronze/@concat('bronze/', dataset().folder_name)`
  - `ds_http_customers`: HTTP JSON source reading raw customer JSON from GitHub
  - `ds_json_bronze`: ADLS Gen2 JSON sink at `retail/bronze/customer/customers.json`
- **Pipeline Activities** (chained sequentially on success):
  1. `Copy_Transactions` → `retail/bronze/transaction/transactions.parquet` (30 rows, 1,757 bytes)
  2. `Copy_Stores` → `retail/bronze/store/stores.parquet` (5 rows, 867 bytes)
  3. `Copy_Products` → `retail/bronze/product/products.parquet` (10 rows, 1,239 bytes)
  4. `Copy_Customers` → `retail/bronze/customer/customers.json` (50 rows, 8,217 bytes)

### 3. Security & Databricks Configuration (`notebooks/00_config.ipynb`)
- Storage credentials are never hardcoded in notebooks.
- The ADLS Gen2 account key is stored in Azure Key Vault (`kv-retail-project1912`) as `adls-key` and accessed via a Databricks secret scope (`retail-scope`):
  ```python
  storage_key = dbutils.secrets.get(scope="retail-scope", key="adls-key")
  spark.conf.set(
      f"fs.azure.account.key.{storage_account}.dfs.core.windows.net",
      storage_key
  )
  ```
- Defines `base_path`, `bronze_path`, `silver_path`, and `gold_path` over `abfss://retail@stretailproject1.dfs.core.windows.net`.

### 4. Silver Layer — Cleaning, Quality Checks & Enrichment (`notebooks/01_bronze_to_silver.ipynb`)
- **Reads Bronze files**: Parquet datasets for transactions, stores, and products; multiline JSON (`option("multiline", "true")`) for customers.
- **Standardization & Deduplication**:
  - Casts IDs (`int`/`long`), `price` (`decimal(10,2)`), and dates (`to_date`)
  - Trims and standardizes text casing (`initcap(trim(...))` for names/categories/cities/locations, `lower(trim(...))` for emails)
  - Filters out null primary keys and drops duplicates on `customer_id`, `product_id`, `store_id`, and `transaction_id`
  - Appends `silver_load_timestamp` (`current_timestamp()`)
- **Data Quality & Referential Integrity Checks**:
  - Verified `0` duplicate keys and `0` null IDs/dates across all four Silver tables
  - Executed `left_anti` joins between `df_silver_transactions` and dimension DataFrames (`df_silver_customers`, `df_silver_products`, `df_silver_stores`) confirming `0` orphaned transactions
- **Enrichment & Delta Persistence**:
  - Joins transactions with products (`inner`), stores (`inner`), and customers (`left`), and computes `total_amount = quantity * price`
  - Saves 5 Delta datasets under `retail/silver/`:
    - `customers` (50 rows)
    - `products` (10 rows)
    - `stores` (5 rows)
    - `transactions` (30 rows)
    - `retail_transactions` (30 enriched rows; total quantity = `101`, total sales = `134570.74`)

### 5. Gold Layer — Business Aggregations & Table Registration (`notebooks/02_silver_to_gold.ipynb`)
Reads `retail/silver/retail_transactions` and builds 3 business-level Delta tables saved under `retail/gold/` and registered in the Databricks `default` schema for BI consumption:

| Gold Dataset / Table | Grain | Metrics | Row Count |
| :--- | :--- | :--- | :---: |
| `sales_summary` (`default.gold_sales_summary`) | `transaction_date`, `product_id`, `product_name`, `category`, `store_id`, `store_name`, `location` | `total_quantity`, `total_sales`, `total_transactions`, `avg_transaction_value` | `30` |
| `store_performance` (`default.gold_store_performance`) | `store_id`, `store_name`, `location` | `total_quantity`, `total_sales`, `total_transactions` | `5` |
| `category_performance` (`default.gold_category_performance`) | `category` | `total_quantity`, `total_sales`, `total_transactions` | `4` |

Includes automated reconciliation assertions verifying that total sales (`134,570.74`) and total quantity (`101`) match across Silver and all Gold tables within a `0.01` tolerance.

### 6. End-to-End ADF Orchestration (`pl_retail_medallion_orchestration`)
- Added the `ls_databricks` linked service pointing to `adb-retail-project` (`existingClusterId`: `1218-081028-tyh3xzfm`).
- Built master pipeline `pl_retail_medallion_orchestration` chaining:
  1. `Run_Bronze_Ingestion` (`ExecutePipeline` → `pl_bronze_ingestion`) — `2m 17s`
  2. `Run_Silver_Notebook` (`DatabricksNotebook` → `/Users/sreejithvm65@gmail.com/Retail_Project/01_bronze_to_silver`) — `2m 39s`
  3. `Run_Gold_Notebook` (`DatabricksNotebook` → `/Users/sreejithvm65@gmail.com/Retail_Project/02_silver_to_gold`) — `1m 31s`
- Verified end-to-end triggered run (`0aadc071-274b-4fbf-a936-9fd9f947f2c4`) succeeded across all activities.

### 7. Power BI Semantic Model & Analytics Dashboard
- Connected Power BI / Microsoft Fabric to Azure Databricks `default` schema (`gold_sales_summary`, `gold_store_performance`, `gold_category_performance`).
- Packaged as:
  - [`powerbi/SM_Retail_Project.pbix`](powerbi/SM_Retail_Project.pbix) — Semantic model
  - [`powerbi/BI_Retail_Project.pbix`](powerbi/BI_Retail_Project.pbix) — **Retail Sales Analytics** report
- **Dashboard Highlights**:
  - **KPI Cards**: Total Sales `134.57K` (`134,570.74`), Total Quantity `101`, Total Transactions `30`, Average Transaction Value `4.49K`
  - **Monthly Sales Trend**: Column chart of Total Sales by Month
  - **Product Performance Table**: Quantity and sales breakdown per product and category
  - **Category Share Donut**: Electronics (`99.78K` / `74.15%`), Fitness (`23.77K` / `17.67%`), Accessories (`9.98K` / `7.41%`), Stationery
  - **Store Performance Bar Chart**: Tech World Outlet (Bangalore), High Street Store (Delhi), Mega Plaza (Chennai), Downtown Mini Store (Pune), City Mall Store (Mumbai)

---

## Validation & Reconciliation Results

| Check | Verified Output |
| :--- | :--- |
| Azure SQL source row counts | `products`: 10, `stores`: 5, `transactions`: 30 |
| Bronze ADLS files | `transactions.parquet` (30), `stores.parquet` (5), `products.parquet` (10), `customers.json` (50) |
| Silver referential integrity (`left_anti`) | 0 missing customers, 0 missing products, 0 missing stores |
| Silver `retail_transactions` | 30 rows, Total Quantity: `101`, Total Sales: `134570.74` |
| Gold row counts | `sales_summary`: 30, `store_performance`: 5, `category_performance`: 4 |
| Store totals (`gold_store_performance`) | Bangalore: `42,186.91` · Delhi: `37,333.92` · Chennai: `29,284.99` · Pune: `24,072.92` · Mumbai: `1,692.00` (Sum: `134,570.74`) |
| ADF orchestration run | `pl_retail_medallion_orchestration` — All 3 stages Succeeded |

---

## How to Redeploy / Reproduce

1. **Provision Azure Resources**:
   - Create an Azure SQL Server + Database (`retaildb`), ADLS Gen2 storage account (hierarchical namespace enabled, container `retail` with `bronze/`, `silver/`, `gold/`), Azure Data Factory, Azure Key Vault, and Azure Databricks workspace.
   - Load `products`, `stores`, and `transactions` into `retaildb`.
2. **Deploy ADF via ARM Template**:
   - Import [`adf/ARMTemplateForFactory.json`](adf/ARMTemplateForFactory.json) and [`adf/ARMTemplateParametersForFactory.json`](adf/ARMTemplateParametersForFactory.json) into your Azure Data Factory instance.
   - Supply your SQL password, ADLS account key, HTTP credentials (or switch `ls_http_github` to Anonymous), and Databricks access token at deployment time.
   - *Note*: In the exported ARM template, `ds_http_customers` points `relativeUrl` to the original root path `Sreejith08-3/Azure-Retail-Data-Pipeline/main/customers%20%281%29.json`. After repository organization, the file resides at [`data/customers.json`](data/customers.json) (`Sreejith08-3/Azure-Retail-Data-Pipeline/main/data/customers.json`), so update `ds_http_customers` `relativeUrl` accordingly when redeploying.
3. **Configure Databricks**:
   - Store the ADLS account key as `adls-key` in Azure Key Vault and bind a Databricks secret scope named `retail-scope`.
   - Import the notebooks from [`notebooks/`](notebooks/) into `/Users/<your-user>/Retail_Project/` and attach them to your cluster.
4. **Run & Visualize**:
   - Trigger `pl_retail_medallion_orchestration` in ADF.
   - Open [`powerbi/SM_Retail_Project.pbix`](powerbi/SM_Retail_Project.pbix) / [`powerbi/BI_Retail_Project.pbix`](powerbi/BI_Retail_Project.pbix) in Power BI and update the Databricks connection details if pointing to a new workspace.

---

## Screenshots

All 59 build, validation, and dashboard screenshots have been sorted and renamed by phase in [`screenshots/`](screenshots/README.md).
