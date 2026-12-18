# Project Screenshots Index

All 59 screenshots captured during the build, validation, orchestration, and reporting phases, organized chronologically by phase.

---

## 01 — Azure Setup (`01_azure_setup/`)

| # | File | Description |
| :-: | :--- | :--- |
| 01 | [01_resource_group_overview.png](01_azure_setup/01_resource_group_overview.png) | Resource group `rg-retail-project` showing Databricks, ADF, SQL DB, SQL Server, and Storage Account |
| 02 | [02_adls_retail_container_folders.png](01_azure_setup/02_adls_retail_container_folders.png) | ADLS Gen2 `retail` container with `bronze`, `silver`, and `gold` directories |
| 03 | [03_azure_sql_create_and_insert_tables.png](01_azure_setup/03_azure_sql_create_and_insert_tables.png) | Azure SQL Query Editor running DDL/DML scripts for `products`, `stores`, and `transactions` |
| 04 | [04_azure_sql_row_count_verification.png](01_azure_setup/04_azure_sql_row_count_verification.png) | Row count verification in `retaildb` (`products`: 10, `stores`: 5, `transactions`: 30) |

---

## 02 — ADF Bronze Ingestion (`02_adf_bronze_ingestion/`)

| # | File | Description |
| :-: | :--- | :--- |
| 01 | [01_ls_azuresql_select_connector.png](02_adf_bronze_ingestion/01_ls_azuresql_select_connector.png) | Selecting Azure SQL Database connector for linked service |
| 02 | [02_ls_azuresql_config.png](02_adf_bronze_ingestion/02_ls_azuresql_config.png) | Configuring `ls_azuresql` (`sql-retail-project19` / `retaildb`) |
| 03 | [03_ls_adls_select_connector.png](02_adf_bronze_ingestion/03_ls_adls_select_connector.png) | Selecting Azure Data Lake Storage Gen2 connector |
| 04 | [04_ls_adls_config.png](02_adf_bronze_ingestion/04_ls_adls_config.png) | Configuring `ls_adls` (`stretailproject1`) with test connection succeeded |
| 05 | [05_ls_http_github_select_connector.png](02_adf_bronze_ingestion/05_ls_http_github_select_connector.png) | Selecting HTTP connector for GitHub raw data |
| 06 | [06_ls_http_github_config.png](02_adf_bronze_ingestion/06_ls_http_github_config.png) | Configuring `ls_http_github` (`https://raw.githubusercontent.com/`) |
| 07 | [07_linked_services_overview.png](02_adf_bronze_ingestion/07_linked_services_overview.png) | Overview of the 3 Bronze linked services (`ls_adls`, `ls_azuresql`, `ls_http_github`) |
| 08 | [08_ds_sql_table_select_connector.png](02_adf_bronze_ingestion/08_ds_sql_table_select_connector.png) | Creating Azure SQL dataset `ds_sql_table` |
| 09 | [09_ds_sql_table_parameters.png](02_adf_bronze_ingestion/09_ds_sql_table_parameters.png) | Adding `table_name` parameter on `ds_sql_table` |
| 10 | [10_ds_sql_table_dynamic_expression.png](02_adf_bronze_ingestion/10_ds_sql_table_dynamic_expression.png) | Setting `@dataset().table_name` expression on `ds_sql_table` |
| 11 | [11_ds_sql_table_connection_config.png](02_adf_bronze_ingestion/11_ds_sql_table_connection_config.png) | Completed `ds_sql_table` connection (`dbo.@dataset().table_name`) |
| 12 | [12_ds_parquet_bronze_select_connector.png](02_adf_bronze_ingestion/12_ds_parquet_bronze_select_connector.png) | Selecting ADLS Gen2 connector for Parquet sink dataset |
| 13 | [13_ds_parquet_bronze_select_format.png](02_adf_bronze_ingestion/13_ds_parquet_bronze_select_format.png) | Selecting Parquet format for `ds_parquet_bronze` |
| 14 | [14_ds_parquet_bronze_connection_config.png](02_adf_bronze_ingestion/14_ds_parquet_bronze_connection_config.png) | Configuring `ds_parquet_bronze` dynamic folder/file path and Snappy compression |
| 15 | [15_ds_http_customers_select_connector.png](02_adf_bronze_ingestion/15_ds_http_customers_select_connector.png) | Selecting HTTP connector for `ds_http_customers` |
| 16 | [16_ds_http_customers_select_format.png](02_adf_bronze_ingestion/16_ds_http_customers_select_format.png) | Selecting JSON format for `ds_http_customers` |
| 17 | [17_ds_http_customers_connection_config.png](02_adf_bronze_ingestion/17_ds_http_customers_connection_config.png) | Configuring `ds_http_customers` relative URL |
| 18 | [18_ds_json_bronze_select_connector.png](02_adf_bronze_ingestion/18_ds_json_bronze_select_connector.png) | Selecting ADLS Gen2 connector for JSON sink dataset |
| 19 | [19_ds_json_bronze_select_format.png](02_adf_bronze_ingestion/19_ds_json_bronze_select_format.png) | Selecting JSON format for `ds_json_bronze` |
| 20 | [20_ds_json_bronze_set_properties.png](02_adf_bronze_ingestion/20_ds_json_bronze_set_properties.png) | Setting properties for `ds_json_bronze` |
| 21 | [21_ds_json_bronze_connection_config.png](02_adf_bronze_ingestion/21_ds_json_bronze_connection_config.png) | Configuring `ds_json_bronze` path (`retail/bronze/customer/customers.json`) |
| 22 | [22_pipeline_copy_transactions_source.png](02_adf_bronze_ingestion/22_pipeline_copy_transactions_source.png) | `pl_bronze_ingestion` — `Copy_Transactions` source configuration |
| 23 | [23_pipeline_copy_transactions_sink.png](02_adf_bronze_ingestion/23_pipeline_copy_transactions_sink.png) | `pl_bronze_ingestion` — `Copy_Transactions` sink configuration |
| 24 | [24_pipeline_copy_stores_sink.png](02_adf_bronze_ingestion/24_pipeline_copy_stores_sink.png) | `pl_bronze_ingestion` — `Copy_Stores` sink configuration |
| 25 | [25_pipeline_copy_products_sink.png](02_adf_bronze_ingestion/25_pipeline_copy_products_sink.png) | `pl_bronze_ingestion` — `Copy_Products` sink configuration |
| 26 | [26_pipeline_copy_customers_sink.png](02_adf_bronze_ingestion/26_pipeline_copy_customers_sink.png) | `pl_bronze_ingestion` — `Copy_Customers` sink configuration (`Array of objects`) |
| 27 | [27_pipeline_bronze_debug_succeeded.png](02_adf_bronze_ingestion/27_pipeline_bronze_debug_succeeded.png) | `pl_bronze_ingestion` debug run succeeded across all 4 Copy activities |
| 28 | [28_pipeline_copy_customers_run_details.png](02_adf_bronze_ingestion/28_pipeline_copy_customers_run_details.png) | `Copy_Customers` run details (50 rows read/written, 10.517 KB → 8.217 KB) |
| 29 | [29_adls_bronze_folders_verified.png](02_adf_bronze_ingestion/29_adls_bronze_folders_verified.png) | ADLS `retail/bronze` listing `customer`, `product`, `store`, `transaction` |
| 30 | [30_adls_bronze_customer_folder.png](02_adf_bronze_ingestion/30_adls_bronze_customer_folder.png) | ADLS `retail/bronze/customer/customers.json` (8.02 KiB) |
| 31 | [31_adls_bronze_customers_json_preview.png](02_adf_bronze_ingestion/31_adls_bronze_customers_json_preview.png) | Preview of landed `customers.json` in Azure Portal |
| 32 | [32_adls_bronze_products_parquet_preview.png](02_adf_bronze_ingestion/32_adls_bronze_products_parquet_preview.png) | Verification of landed `products.parquet` in ADLS |
| 33 | [33_adls_bronze_store_folder.png](02_adf_bronze_ingestion/33_adls_bronze_store_folder.png) | ADLS `retail/bronze/store/stores.parquet` (867 B) |
| 34 | [34_adls_bronze_transaction_folder.png](02_adf_bronze_ingestion/34_adls_bronze_transaction_folder.png) | ADLS `retail/bronze/transaction/transactions.parquet` (1.72 KiB) |

---

## 03 — Databricks Medallion Processing (`03_databricks_medallion/`)

| # | File | Description |
| :-: | :--- | :--- |
| 01 | [01_databricks_compute_cluster_config.png](03_databricks_medallion/01_databricks_compute_cluster_config.png) | Creating `retail-project-cluster` (`18 LTS`, Photon, Single node `Standard_D4ds_v4`) |
| 02 | [02_notebook_00_config_adls_auth.png](03_databricks_medallion/02_notebook_00_config_adls_auth.png) | Running `00_config` with Key Vault-backed secret scope `retail-scope` |
| 03 | [03_notebook_01_bronze_to_silver_save.png](03_databricks_medallion/03_notebook_01_bronze_to_silver_save.png) | `01_bronze_to_silver` saving Silver Delta tables to ADLS |
| 04 | [04_notebook_02_silver_to_gold_validation.png](03_databricks_medallion/04_notebook_02_silver_to_gold_validation.png) | `02_silver_to_gold` validating Gold Delta row counts (30, 5, 4) |
| 05 | [05_adls_silver_delta_folders.png](03_databricks_medallion/05_adls_silver_delta_folders.png) | ADLS `retail/silver` showing `customers`, `products`, `retail_transactions`, `stores`, `transactions` |
| 06 | [06_adls_gold_delta_folders.png](03_databricks_medallion/06_adls_gold_delta_folders.png) | ADLS `retail/gold` showing `category_performance`, `sales_summary`, `store_performance` |

---

## 04 — ADF End-to-End Orchestration (`04_adf_orchestration/`)

| # | File | Description |
| :-: | :--- | :--- |
| 01 | [01_ls_databricks_select_connector.png](04_adf_orchestration/01_ls_databricks_select_connector.png) | Selecting Azure Databricks compute linked service |
| 02 | [02_ls_databricks_config.png](04_adf_orchestration/02_ls_databricks_config.png) | Configuring `ls_databricks` (`adb-retail-project`, connection successful) |
| 03 | [03_pipeline_browse_databricks_notebooks.png](04_adf_orchestration/03_pipeline_browse_databricks_notebooks.png) | Browsing Databricks workspace `/Users/.../Retail_Project/` from ADF |
| 04 | [04_pipeline_silver_notebook_activity.png](04_adf_orchestration/04_pipeline_silver_notebook_activity.png) | Configuring `Run_Silver_Notebook` activity |
| 05 | [05_pipeline_gold_notebook_activity.png](04_adf_orchestration/05_pipeline_gold_notebook_activity.png) | Chaining `Run_Gold_Notebook` after `Run_Silver_Notebook` |
| 06 | [06_pipeline_publish_orchestration.png](04_adf_orchestration/06_pipeline_publish_orchestration.png) | Publishing `pl_retail_medallion_orchestration` |
| 07 | [07_pipeline_run_in_progress.png](04_adf_orchestration/07_pipeline_run_in_progress.png) | Triggered pipeline run in progress in ADF Monitor |
| 08 | [08_pipeline_orchestration_succeeded.png](04_adf_orchestration/08_pipeline_orchestration_succeeded.png) | Full orchestration run succeeded (`Run_Bronze_Ingestion` → `Run_Silver_Notebook` → `Run_Gold_Notebook`) |
| 09 | [09_adf_arm_template_exported.png](04_adf_orchestration/09_adf_arm_template_exported.png) | Exporting ADF ARM template notification |
| 10 | [10_adf_arm_template_page.png](04_adf_orchestration/10_adf_arm_template_page.png) | ADF Manage → ARM template export view |

---

## 05 — Power BI Reporting (`05_powerbi_reporting/`)

| # | File | Description |
| :-: | :--- | :--- |
| 01 | [01_powerbi_get_data_databricks.png](05_powerbi_reporting/01_powerbi_get_data_databricks.png) | Connecting Power BI / Fabric Power Query to Azure Databricks catalog |
| 02 | [02_powerbi_select_gold_tables.png](05_powerbi_reporting/02_powerbi_select_gold_tables.png) | Selecting `gold_category_performance`, `gold_sales_summary`, and `gold_store_performance` |
| 03 | [03_powerbi_preview_store_performance.png](05_powerbi_reporting/03_powerbi_preview_store_performance.png) | Previewing `gold_store_performance` data in Power Query |
| 04 | [04_powerbi_report_editor_view.png](05_powerbi_reporting/04_powerbi_report_editor_view.png) | `BI_Retail_Project` report editor showing fields and visuals |
| 05 | [05_powerbi_retail_sales_dashboard.png](05_powerbi_reporting/05_powerbi_retail_sales_dashboard.png) | Final **Retail Sales Analytics** dashboard |
