# End-to-End Food Delivery Pipeline

An end-to-end cloud data engineering project that builds a scalable analytics pipeline using AWS S3, Snowflake, dbt, Airflow, and AI-ready data models for a food delivery platform.

## Project Overview

This project implements a production-style analytics pipeline for a food delivery platform. Raw CSV datasets are ingested into Amazon S3, loaded securely into Snowflake via Storage Integration and External Stages, transformed with dbt using a Medallion Architecture (`RAW → STAGING → MARTS`), and orchestrated with Airflow for automated, repeatable execution.

## Core Components

- **Amazon S3**: Cloud object storage for landing raw CSV datasets.
- **Snowflake**: Central cloud data warehouse for secure loading and analytics processing.
- **Storage Integration + External Stages**: Secure Snowflake-to-S3 access without hardcoded credentials.
- **dbt**: Declarative SQL transformations and modular data modeling across medallion layers.
- **Apache Airflow**: Workflow orchestration for ingestion and transformation scheduling.

## Data Architecture

- **RAW Layer**: Directly loaded source-aligned data from S3.
- **STAGING Layer**: Cleaned, standardized, and conformed datasets.
- **MARTS Layer**: Analytics-ready models for BI dashboards and downstream AI use cases.

## Engineering Practices

- Role-based security and controlled data access
- Automated cloud ingestion and transformation workflows
- Scalable, modular modeling for reliable analytics delivery