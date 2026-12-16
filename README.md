## Microsoft Fabric Implementation

The data engineering workflow was implemented using Microsoft Fabric, combining Lakehouse storage, Warehouse layers, Data Pipelines, and PySpark notebooks.

### 1. Lakehouse

The Lakehouse serves as the initial storage layer for the raw hotel booking dataset.

![Lakehouse](visuals/02_Microsoft_Fabric_Activities_and_Pipeline/Lakehouse.png)

### 2. Data Pipeline Orchestration

A centralized Data Pipeline orchestrates the end-to-end ETL workflow, coordinating data movement, notebook execution, conditional loading, and table truncation.

![Full Pipeline](visuals/02_Microsoft_Fabric_Activities_and_Pipeline/Full%20Pipeline.png)

### 3. Pipeline Parameters

Parameters control the execution of individual dimension and fact loading processes, allowing selected data warehouse components to be loaded independently.

![Pipeline Parameters](visuals/02_Microsoft_Fabric_Activities_and_Pipeline/Parameters.png)

### 4. Dimension Loading Workflow

Dimension loading follows a structured process involving truncation, notebook execution, and copying the processed data into the Data Warehouse.

![Dimension Loading Example](visuals/02_Microsoft_Fabric_Activities_and_Pipeline/Load%20Dimension%20Example.png)

### 5. Warehouse Architecture

The solution uses three Warehouse layers:

- **ODS:** Stores ingested source data.
- **STG:** Stores cleaned and transformed data.
- **DWH:** Stores the final dimensional model.

![Warehouse Overview](visuals/02_Microsoft_Fabric_Activities_and_Pipeline/Warehouse%20(1).png)

![Warehouse Tables](visuals/02_Microsoft_Fabric_Activities_and_Pipeline/Warehouse%20(2).png)

### 6. Pipeline Activities

Fabric activities coordinate the execution of the different data processing and loading steps.

![Pipeline Activities](visuals/02_Microsoft_Fabric_Activities_and_Pipeline/Activities.png)

### 7. Final Data Warehouse Tables

The final Data Warehouse contains six dimension tables and one fact table, forming the analytical foundation of the project.

![Final Warehouse Tables](visuals/02_Microsoft_Fabric_Activities_and_Pipeline/Final%20Tables.png)

---

## Semantic Model

The Power BI semantic model is built on top of the final Data Warehouse, defining relationships between fact and dimension tables and providing DAX measures for business analysis.

![Semantic Model](visuals/03_Semantic_Model/se%20Semantic%20Model.png)

### Key DAX Measures

- Total Bookings
- Canceled Bookings
- Confirmed Bookings
- Cancellation Rate
- Average ADR
- Total Room Revenue
- Average Lead Time
- Total Stay Nights
- Total Guests
- Repeat Customers
- Repeat Customer Rate
- Average Booking Changes
- Average Waiting Days

---

## Power BI Dashboard

The interactive Power BI dashboard provides multiple analytical perspectives on hotel booking data, covering booking trends, cancellation behavior, hotel performance, customer segments, market distribution, guest information, and services.

### 00. Landing Page

![Landing Page](visuals/04_Power_BI_Dashboard/00_Landing%20Page.png)

### 01. Hotel Booking Overview

![Hotel Booking Overview](visuals/04_Power_BI_Dashboard/01_Hotel%20Booking%20Overview.png)

### 02. Cancellation Analysis

![Cancellation Analysis](visuals/04_Power_BI_Dashboard/02_Cancellation%20Analysis.png)

### 03. Hotel Performance

![Hotel Performance](visuals/04_Power_BI_Dashboard/03_Hotel%20Performance.png)

### 04. Customer Analysis

![Customer Analysis](visuals/04_Power_BI_Dashboard/04_Cutomer%20Analysis.png)

### 05. Market and Distribution Analysis

![Market and Distribution Analysis](visuals/04_Power_BI_Dashboard/05_Market%20and%20Distribution%20Analysis.png)

### 06. Guests Analysis

![Guests Analysis](visuals/04_Power_BI_Dashboard/06_Guests%20Analysis.png)

### 07. Service Analysis

![Service Analysis](visuals/04_Power_BI_Dashboard/07_Service%20Analysis.png)
