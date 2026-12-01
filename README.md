# SQL Data Warehouse Project

**Building a Modern Data Warehouse with SQL Server | Data Engineering Portfolio Project**

## Overview

This project focuses on designing and building a modern SQL data warehouse using **Microsoft SQL Server**, following the Medallion Architecture (Bronze, Silver, and Gold).

The goal is to consolidate data from CRM and ERP source systems, implement ETL processes, resolve data quality issues, and transform raw data into a structured, analytics-ready warehouse.

This is my first end-to-end Data Engineering project, built as a practical exercise in SQL development, data integration, data modelling, and warehouse architecture.

## Architecture

The warehouse follows a three-layer Medallion Architecture:

| Layer | Description |
|---|---|
| **Bronze** | Raw data ingested from CRM and ERP CSV files with minimal transformation. |
| **Silver** | Cleaned, standardized, validated, and integrated data. |
| **Gold** | Business-ready data organized into fact and dimension tables using a Star Schema. |

**Data Flow:**

`CRM / ERP → Bronze → Silver → Gold → Analytics`

## Project Objectives

- Design and implement a modern data warehouse.
- Build ETL pipelines using SQL Server.
- Integrate data from multiple source systems.
- Clean, standardize, and validate source data.
- Develop analytical fact and dimension tables.
- Implement data quality checks.
- Document the architecture, data flow, and data models.

## Tech Stack

- **Database:** Microsoft SQL Server
- **Query Language:** T-SQL
- **Database Management:** SQL Server Management Studio (SSMS)
- **Architecture:** Medallion Architecture
- **Data Modelling:** Star Schema
- **Documentation & Diagrams:** Draw.io
- **Version Control:** Git & GitHub

## Repository Structure

```text
sql-data-warehouse-project/
│
├── 00_setup/               # Project setup and configuration
│
├── 01_datasets/
│   ├── source_crm/         # CRM source files
│   └── source_erp/         # ERP source files
│
├── 02_docs/                # Project documentation
│
├── 03_scripts/
│   ├── init_database.sql   # Database initialization
│   ├── bronze/             # Raw data ingestion
│   ├── silver/             # Data cleaning and transformation
│   └── gold/               # Analytical data models
│
├── 04_tests/               # Data quality and validation scripts
│
└── README.md
```

## Key Learning Outcomes

- SQL development and stored procedures
- ETL pipeline design and implementation
- Data cleaning and transformation
- Relational database design
- Fact and dimension modelling
- Star schema and dimensional modelling
- Data quality assurance
- Data warehouse documentation

## Project Status

🚧 **In Progress**

This project is part of my ongoing journey into Data Engineering, with a focus on developing practical skills in building reliable, scalable, and analytics-ready data systems.

## Acknowledgement

Project structure and learning guidance inspired by **Data With Baraa's SQL Data Warehouse from Scratch**.

Original learning resource: [Data With Baraa – SQL Data Warehouse Project](https://github.com/DataWithBaraa/sql-data-warehouse-project).

## About Me

**Oyeniyi Adedoyin Emmanuel**

I'm a Pharmacist and UX/Product Designer transitioning into Data Engineering, with a growing interest in data systems, analytics, and technology-driven problem solving.

My background spans healthcare, pharmaceutical regulatory affairs, research, and digital product development. I hold a Bachelor of Pharmacy degree from the University of Lagos.

I'm particularly interested in the intersection of data, technology, and healthcare, and in building systems that turn complex information into meaningful insights.

- **Location:** Lagos, Nigeria
- **Interests:** Data Engineering, Health Informatics, Data Analytics, Digital Health
- **Connect:** [LinkedIn](YOUR_LINKEDIN_URL) | [GitHub](YOUR_GITHUB_URL)
