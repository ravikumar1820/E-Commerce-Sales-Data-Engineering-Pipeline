# E-Commerce Sales Data Engineering Pipeline

## Project Overview
This project focuses on building an end-to-end E-Commerce Sales Data Engineering Pipeline using **Databricks and PySpark**.

The pipeline follows the **Medallion Architecture (Bronze → Silver → Gold)** to ingest, clean, transform, validate, and prepare e-commerce order data for business analytics.

## Technologies Used
- Databricks Free Edition
- Apache Spark / PySpark
- Lakeflow Spark Declarative Pipelines (SDP)
- Auto Loader (cloudFiles)
- Delta Tables
- Python

## Architecture
The project follows three layers:

### 1. Bronze Layer
- Ingests daily e-commerce CSV files using Auto Loader.
- Preserves original source data.
- Adds ingestion timestamp and source file name.
- Uses a streaming table named `bronze_orders_sdp`.

### 2. Silver Layer
- Cleans and standardizes string columns.
- Removes unnecessary spaces.
- Converts blank values into NULL.
- Converts columns into appropriate data types.
- Calculates order amount using quantity × unit price.
- Separates valid and rejected records.

Tables:
- `silver_orders`
- `silver_orders_rejected`

### 3. Gold Layer
Prepares business-level datasets using delivered orders.

Planned and developed analytics include:
- City-wise sales analysis
- Category-wise sales analysis
- Product-wise sales analysis
- Payment-mode analysis
- Order lifecycle summary
- Overall sales summary

Gold tables:
- `gold_delivered_orders`
- `gold_city_sales`
- `gold_category_sales`
- `gold_product_sales`
- `gold_payment_analysis`
- `gold_order_summary` (pending)
- `gold_sales_summary` (pending)

## Data Processing Workflow

1. Ingest raw e-commerce order data.
2. Store the original data in the Bronze layer.
3. Clean and standardize data in the Silver layer.
4. Apply data type conversions and business validation.
5. Separate valid and rejected records.
6. Prepare delivered-order data.
7. Perform business aggregations in the Gold layer.

## Business Objectives
- Understand city-wise sales performance.
- Identify high-performing product categories.
- Analyze product-level revenue.
- Understand customer payment preferences.
- Track order statuses.
- Prepare reliable datasets for business decision-making.

## Project Status

**Work completed so far:**
- Bronze ingestion implementation.
- Initial Silver cleaning and transformation.
- Silver valid and rejected tables created.
- Gold aggregation implementation work for city, category, product and payment analysis.

**Remaining work:**
- Complete Silver business validation and duplicate handling.
- Complete Gold order summary and overall sales summary.
- Run and verify the complete pipeline.
- Validate and reconcile Gold revenue metrics.

Note: This repository documents work completed so far. Not every pipeline execution and Gold aggregation has been runtime-verified.

## Documentation
Detailed implementation documentation, architecture, transformation logic, validation rules and next steps are available in the `documentation` folder.

## Author
Data Engineering Project | E-Commerce Sales Analytics


