# SQL Data Warehouse Project

Welcome to my SQL Data Warehouse and Analytics Project repository! This project demonstrates an end-to-end data warehousing solution built from scratch—from raw data ingestion to clean, analytics-ready data models.

Project Architecture

This warehouse follows the Medallion Architecture across three distinct layers:
• Bronze Layer: Stores raw, unprocessed data ingested directly from source CSV files (ERP and CRM systems) into SQL Server.
• Silver Layer: Cleanses, standardizes, and normalizes the raw data to resolve data quality issues and prepare it for modeling.
• Gold Layer: Houses business-ready data modeled into a Star Schema (Fact and Dimension tables) optimized for reporting and analytics.

Tech Stack & Tools

• Database Engine: Microsoft SQL Server Express
• SQL IDE: SQL Server Management Studio (SSMS)
• Architecture & Data Modeling: Draw.io
• Project Management: Notion
• Version Control: Git & GitHub

Project Roadmap

• [ ] Setup & Planning: Initialize environment, repository, and architecture diagrams
• [ ] Bronze Layer: Build DDL scripts and BULK INSERT procedures for raw data ingestion
• [ ] Silver Layer: Implement data cleaning, standardization, and validation scripts
• [ ] Gold Layer: Design star schema views (dim_customers, dim_products, fact_sales)
• [ ] Analytics & Reporting: Run exploratory SQL queries for business insights

Credits & Acknowledgments

This project was built as part of the Building a Modern Data Warehouse - Data Engineering Bootcamp by Baraa Khatib Salkini (Data With Baraa).
