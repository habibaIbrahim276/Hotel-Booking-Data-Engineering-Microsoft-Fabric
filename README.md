# Hotel Booking Data Engineering & BI – Microsoft Fabric

An end-to-end Data Engineering and Business Intelligence project built using **Microsoft Fabric** and **Power BI**, transforming raw hotel booking data into a structured data warehouse and interactive analytical dashboards.

The project implements a Lakehouse and Warehouse architecture, orchestrated ETL pipelines, PySpark notebooks, dimensional modeling, and a Power BI semantic model to support hotel booking and business performance analysis.

---

## Project Overview

The project focuses on processing and analyzing hotel booking data for two hotel types:

- City Hotel
- Resort Hotel

The solution covers the complete data workflow, starting from raw source files and ending with business intelligence dashboards.

It is designed to explore booking trends, customer behavior, cancellation patterns, hotel performance, market segments, and service-related metrics.

## Technologies Used

- **Microsoft Fabric**
  - Lakehouse
  - Data Pipelines
  - Fabric Notebooks
  - Fabric Warehouse
- **PySpark**
- **SQL**
- **Power BI**
- **DAX**
- **Data Warehousing**
- **Dimensional Modeling**
- **ETL / Data Pipeline Orchestration**

---

## Project Architecture

The solution follows a multi-layer data architecture combining a Lakehouse with separate Warehouse layers.

![Project Architecture](visuals/01_Project%20Architecture/Architecture.png)

### Data Flow

1. **Source Files:** Hotel booking data provided in CSV format.
2. **Lakehouse:** Stores the raw source data.
3. **ODS Warehouse:** Stores the ingested source data.
4. **STG Warehouse:** Stores cleaned and transformed data.
5. **DWH Warehouse:** Contains the final dimensional model, including dimension and fact tables.
6. **Semantic Model:** Defines relationships between tables and DAX measures.
7. **Power BI:** Presents business insights through interactive dashboards.

---

## Data Modeling

The project uses dimensional modeling to organize hotel booking data for analytical reporting.

The modeling process includes three stages:

### Conceptual Model

![Conceptual Model](visuals/00_Data%20Model/Conceptual%20Model.png)

### Logical Model

![Logical Model](visuals/00_Data%20Model/Logical%20Model.png)

### Physical Model

![Physical Model](visuals/00_Data%20Model/Physical%20Model.png)

### Data Warehouse Schema

The final Data Warehouse consists of:

**Dimension Tables**

- `Dim_Date`
- `Dim_Hotel`
- `Dim_Customer`
- `Dim_Market`
- `Dim_Room`
- `Dim_Service`

**Fact Table**

- `Fact_Booking`

The fact table stores booking-level metrics and connects to the dimension tables through surrogate keys, following a Star Schema design.

---

## Microsoft Fabric Implementation

The project uses Microsoft Fabric to implement and orchestrate the data engineering workflow.

### 1. Lakehouse

The Lakehouse is used as the initial storage layer for raw hotel booking data.

![Lakehouse](visuals/02_Microsoft_Fabric_Activities_and_Pipeline/Lakehouse.png)

### 2. Data Pipeline Orchestration

A Fabric Data Pipeline coordinates the ETL workflow, including data movement, notebook execution, conditional loading, and table truncation.

![Full Pipeline](visuals/02_Microsoft_Fabric_Activities_and_Pipeline/Full%20Pipeline.png)

**Pipeline components:**

- **Parameters:** Control which dimension and fact loading processes should run.
- **Copy Activities:** Move data between the Lakehouse and Warehouse layers.
- **Notebooks:** Perform data cleaning, transformation, and dimensional data preparation.
- **If Conditions:** Control the execution of individual dimension loading processes.
- **Truncate Activities:** Clear target tables before reloading data to prevent duplicate records during reloads.

### 3. Pipeline Parameters

Parameters are configured to control the execution of individual loading processes, including:

- `Run_dim_hotel`
- `Run_dim_customer`
- `Run_dim_market`
- `Run_dim_room`
- `Run_dim_date`
- `Run_dim_service`
- `Run_fact_booking`

![Pipeline Parameters](visuals/02_Microsoft_Fabric_Activities_and_Pipeline/Parameters.png)

### 4. Dimension Loading Workflow

Each dimension follows a controlled loading process involving table truncation, notebook processing, and copying the prepared data into the Warehouse.

![Dimension Loading Example](visuals/02_Microsoft_Fabric_Activities_and_Pipeline/Load%20Dimension%20Example.png)

### 5. Warehouse Layers

The data is organized into three Warehouse layers:

| Layer | Purpose |
| ----- | ----------------------------------- |
| ODS   | Stores ingested source data         |
| STG   | Stores cleaned and transformed data |
| DWH   | Stores the final dimensional model  |

**Warehouse implementation:**

![Warehouse 1](visuals/02_Microsoft_Fabric_Activities_and_Pipeline/Warehouse%20(1).png)

![Warehouse 2](visuals/02_Microsoft_Fabric_Activities_and_Pipeline/Warehouse%20(2).png)

### 6. Fabric Activities

The following activities are used to orchestrate data movement and processing across the different layers.

![Fabric Activities](visuals/02_Microsoft_Fabric_Activities_and_Pipeline/Activities.png)

### 7. Final Data Warehouse Tables

The final Warehouse contains the dimension tables and the fact table used by the semantic model.

![Final Data Warehouse Tables](visuals/02_Microsoft_Fabric_Activities_and_Pipeline/Final%20Tables.png)

---

## Semantic Model

A Power BI semantic model is built on top of the final Data Warehouse.

It includes relationships between the fact and dimension tables and DAX measures used for analytical calculations and reporting.

![Semantic Model](visuals/03_Semantic_Model/se%20Semantic%20Model.png)

### Key DAX Measures

The model includes measures such as:

- Total Bookings
- Canceled Bookings
- Confirmed Bookings
- Cancellation Rate
- Average ADR
- Total Room Revenue
- Average Lead Time
- Total Stay Nights
- Total Guests
- Average Guests per Booking
- Total Customers
- Repeat Customers
- Repeat Customer Rate
- Average Booking Changes
- Average Waiting Days
- Total Distribution Channels

---

## Power BI Dashboard

The final analytical layer is an interactive Power BI dashboard designed to explore hotel booking performance from different business perspectives.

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

---

## Repository Structure

```text
Hotel-Booking-Data-Engineering-Microsoft-Fabric/
│
├── data/
│   └── raw/
│       └── hotel_bookings.csv
│
├── documentation/
│   └── Project_Documentation.word
│
├── visuals/
│   │
│   ├── 00_Data Model/
│   │   ├── Conceptual Model.png
│   │   ├── Logical Model.png
│   │   └── Physical Model.png
│   │
│   ├── 01_Project Architecture/
│   │   └── Architecture.png
│   │
│   ├── 02_Microsoft_Fabric_Activities_and_Pipeline/
│   │   ├── Full Pipeline.png
│   │   ├── Load Dimension Example.png
│   │   ├── Parameters.png
│   │   ├── Warehouse (1).png
│   │   ├── Warehouse (2).png
│   │   ├── Lakehouse.png
│   │   ├── Activities.png
│   │   └── Final Tables.png
│   │
│   ├── 03_Semantic_Model/
│   │   └── se Semantic Model.png
│   │
│   └── 04_Power_BI_Dashboard/
│       ├── 00_Landing Page.png
│       ├── 01_Hotel Booking Overview.png
│       ├── 02_Cancellation Analysis.png
│       ├── 03_Hotel Performance.png
│       ├── 04_Cutomer Analysis.png
│       ├── 05_Market and Distribution Analysis.png
│       ├── 06_Guests Analysis.png
│       └── 07_Service Analysis.png
│
└── README.md
```

---

## Project Documentation

Detailed project documentation, including the data model, data processing workflow, and implementation details, is available in:

`documentation/Project_Documentation.docx`

## Dataset

**Hotel Booking Demand Dataset**

The dataset contains hotel booking records for City Hotels and Resort Hotels, including booking dates, customer information, room types, market segments, distribution channels, pricing, and cancellation status.

The dataset is included in:

`data/raw/hotel_bookings.csv`

---

## Project Status

This repository serves as a project showcase and technical documentation of the Microsoft Fabric implementation, including its architecture, pipeline activities, data warehouse design, semantic model, and Power BI dashboards.

The original Fabric workspace is not currently available for direct execution, so the repository focuses on documenting the implemented solution and presenting its visual evidence.
