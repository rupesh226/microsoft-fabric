# Microsoft Fabric Learning Repository

Hands-on Microsoft Fabric learning repository covering OneLake, Lakehouses, Power BI semantic models, Data Warehouses, Data Engineering, and Real-Time Analytics through practical examples, sample datasets, and notebook/script-based exercises.

---

## Overview

This repository captures my hands-on learning journey with **Microsoft Fabric**.

It is structured as a practical workspace for understanding the main Fabric workloads and how they fit together in an end-to-end analytics platform. The content includes:

- sample datasets
- Spark / Python exercises
- SQL examples
- data engineering practice files
- warehouse notes
- real-time analytics samples
- supporting course slides

The goal of this repository is to build practical familiarity with Fabric concepts, not just theoretical understanding.

---

## Learning Areas Covered

### 1. OneLake and Lakehouses
This section focuses on working with files and datasets in Fabric storage, including sample CSV and JSON data used for learning ingestion and lakehouse-based workflows.

### 2. Power BI & Semantic Models
This section contains sample data used to understand reporting, semantic modeling, and how Fabric connects with the Power BI experience.

### 3. Data Warehouses
This section includes SQL and warehouse-related practice files such as:
- table creation
- cloning concepts
- copy activity notes

### 4. Data Engineering
This section contains Spark and PySpark-oriented exercises such as:
- creating DataFrames
- filtering data
- inferring schema
- joins
- Spark SQL queries
- writing files to Lakehouse
- writing Delta tables
- running Spark jobs

### 5. Real-Time Analytics
This section includes sample data for exploring Fabric real-time analytics concepts.

---

## Repository Structure

```text
microsoft-fabric/
│
├── 2 - OneLake and Lakehouses/
│   ├── products.csv
│   ├── products2.csv
│   ├── sales.csv
│   ├── sales_corrected.csv
│   └── sensor_data.json
│
├── 3 - Power BI & Semantic Models/
│   └── products.csv
│
├── 5 - Data Warehouses/
│   ├── Cloning.txt
│   ├── SQL-commands-create-table.txt
│   └── copy-activity.txt
│
├── 6 - Data Engineering/
│   ├── Create DataFrame.py
│   ├── Filtering.py
│   ├── InferSchema.py
│   ├── Joins.txt
│   ├── ModifySchema.py
│   ├── Spark SQL Queries.txt
│   ├── SparkJob.py
│   ├── Write files to lakehouse.txt
│   ├── Writing Delta Tables.txt
│   ├── data.json
│   └── products.csv
│
├── 7 - Real-Time Analytics/
│   └── company_info.csv
│
└── FabricSlides.pdf
```

> The structure may continue to evolve as more labs, notebooks, and Fabric workloads are added.

---

## What This Repository Demonstrates

This repository is useful for understanding how Microsoft Fabric can support:

- centralized storage with OneLake
- file- and table-based analytics with Lakehouse
- semantic modeling for BI use cases
- SQL-based warehouse learning
- Spark-based data engineering
- real-time analytics concepts
- end-to-end data platform thinking

---

## Tools and Technologies

- **Microsoft Fabric**
- **OneLake**
- **Lakehouse**
- **Power BI / Semantic Models**
- **Fabric Data Warehouse**
- **Spark / PySpark**
- **Delta concepts**
- **SQL**
- **CSV / JSON sample data**

---

## Learning Approach

This repository is organized as a practical lab-style workspace.

The approach followed here is:

1. understand the Fabric concept
2. work with sample data
3. test the feature using small exercises
4. compare behavior across Fabric workloads
5. build confidence through repetition and examples

---

## Intended Audience

This repository may be useful for:

- beginners learning Microsoft Fabric
- data engineers exploring Fabric capabilities
- BI professionals moving into Fabric
- architects wanting a practical Fabric reference
- anyone preparing for project work using Lakehouse, Warehouse, Spark, or Real-Time Analytics

---

## Suggested Enhancements

As the repository grows, the following improvements would make it even stronger:

- add a notebook index
- add a short README inside each topic folder
- standardize filenames for readability
- add screenshots of Fabric workspace components
- add architecture diagrams
- add setup instructions for reproducing the examples
- add a section for key learnings and observations

---

## How to Use This Repository

1. Clone the repository
2. Review the folders by Fabric topic
3. Open the relevant scripts, notes, and datasets
4. Reproduce the examples in your Microsoft Fabric environment
5. Extend the exercises with your own datasets and experiments

---

## Notes

This repository is primarily for **learning and experimentation**.  
Some files are training notes, sample data, or practice scripts rather than production-ready implementations.

---

## Author

**Rupesh Kumar**

This repository documents my practical learning journey with Microsoft Fabric across data engineering, analytics, warehousing, semantic modeling, and real-time analytics.
