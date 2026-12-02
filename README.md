# AZURE_DATAFACTORY_ENDTOEND_INCREMENTALLOAD_SALES_PROJECT

![Azure Data Factory](logo.png)

## Overview

This project demonstrates an end-to-end **Sales Data Integration and Incremental Data Loading solution using Azure Data Factory (ADF)**.

The objective is to build automated and parameterized ETL pipelines that ingest sales data, perform data transformations, and load data into the target environment efficiently.

The solution supports both **Full Load and Incremental Load** mechanisms to process new and updated records while reducing unnecessary data processing.

It also demonstrates the implementation of **SCD Type 1** to maintain updated records in the target dataset.

---

## Project Objectives

- Build end-to-end ETL pipelines using Azure Data Factory.
- Implement full and incremental data loading.
- Automate data ingestion and transformation.
- Create parameterized and reusable pipelines.
- Implement SCD Type 1 for handling updated records.
- Integrate Azure services for scalable data processing.
- Secure sensitive information using Azure Key Vault.
- Develop an efficient and reliable data integration solution.

---

## Architecture

The project follows an end-to-end data integration workflow:

**Source Data → Azure Data Factory → Data Transformation → Incremental Load → Target Data**

             SOURCE SYSTEMS
                   |
                   |
          SQL / MySQL Database
                   |
                   |
          Azure Data Factory
                   |
          -------------------
          |                 |
     Linked Services    Integration
                         Runtime
          |                 |
          -------------------
                   |
                   |
              Datasets
                   |
                   |
               Pipelines
                   |
          -------------------
          |                 |
       Data Flow       Incremental
      Transformations     Loading
          |                 |
          -------------------
                   |
                   |
             Target Database
                   |
                   |
             Sales Reporting

### Workflow

1. **Data Ingestion:** Connect to the source system and extract sales data.
2. **Pipeline Orchestration:** Use Azure Data Factory to manage and execute pipeline activities.
3. **Full Load:** Load the complete dataset during the initial execution.
4. **Incremental Load:** Identify and process only new or modified records.
5. **Data Transformation:** Apply the required transformations to prepare the data.
6. **SCD Type 1:** Update existing records with the latest information.
7. **Data Loading:** Load the processed data into the target environment.

---

## Technologies Used

| Technology | Purpose |
|---|---|
| Azure Data Factory | ETL pipeline development and orchestration |
| Azure Data Lake Storage Gen2 | Cloud data storage |
| Azure SQL / SQL | Data querying and processing, where configured |
| Azure Key Vault | Secure credential management |
| SQL | Data transformation and incremental load logic |
| Git & GitHub | Version control and project documentation |

---

## Key Features

### 1. Full Load

- Loads the complete source dataset during the initial execution.
- Establishes the initial target data.
- Useful for initial data migration and synchronization.

### 2. Incremental Load

- Processes only newly inserted or modified records.
- Uses a watermark-based approach where configured.
- Reduces unnecessary data processing.
- Improves pipeline efficiency.

### 3. Parameterized Pipelines

- Uses parameters to make pipelines reusable.
- Reduces hardcoding.
- Makes pipeline execution more flexible.

### 4. SCD Type 1

- Handles updates to existing records.
- Overwrites old values with the latest values.
- Maintains the latest version of the data without preserving historical changes.

### 5. Secure Credential Management

- Uses Azure Key Vault for secure credential management.
- Avoids storing sensitive credentials directly in pipeline configurations.

---

## Project Structure

```text
The following is the actual folder and file structure maintained in this GitHub repository.

AZURE_DATAFACTORY_ENDTOEND_INCREMENTALLOAD_SALES_PROJECT/
│
├── DATA_FLOW/
│   └── Data Flow JSON configurations
│
├── DATA_SET/
│   └── Dataset JSON configurations
│
├── FACTORY/
│   └── Azure Data Factory configuration
│
├── INTEGRATION_RUNTIME/
│   └── Integration Runtime configurations
│
├── LINKED_SERVICE/
│   └── Linked Service JSON configurations
│
├── PIPELINES/
│   └── Pipeline JSON configurations
│
├── TRIGGERS/
│   └── Trigger JSON configurations
│
├── Publish_Config.json
│
├── logo.png
│
└── README.md
```

*The folder structure above is a suggested organization for the repository. Keep only folders and files that actually exist in your GitHub project.*

---

## How to Execute the Project

1. Create an Azure account and access the Azure Portal.
2. Create an Azure Data Factory instance.
3. Configure the required source and target connections.
4. Configure Azure Data Lake Storage Gen2 if required by the pipeline.
5. Set up Azure Key Vault for secure credentials.
6. Import or create the required datasets and linked services.
7. Configure the pipeline parameters.
8. Execute the Full Load pipeline for the initial data load.
9. Execute the Incremental Load pipeline to process new or modified records.
10. Monitor pipeline execution through the Azure Data Factory Monitor hub.
11. Validate the loaded data in the target environment.

---

## Skills Demonstrated

### Azure Data Engineering

- Azure Data Factory
- Azure Data Lake Storage Gen2
- ETL Pipeline Development
- Pipeline Orchestration
- Incremental Data Loading
- Full Data Loading
- Parameterized Pipelines
- SCD Type 1
- Azure Key Vault

### SQL and Data Processing

- SQL Queries
- Data Transformation
- Data Integration
- Data Validation
- Incremental Load Logic
- Data Processing

### Development Tools

- Azure Portal
- Azure Data Factory Studio
- Git
- GitHub

---

## Key Learnings

Through this project, I gained practical experience in:

- Designing end-to-end ETL workflows.
- Building and managing Azure Data Factory pipelines.
- Understanding full load versus incremental load strategies.
- Implementing reusable and parameterized pipelines.
- Managing changing records using SCD Type 1.
- Securing credentials using Azure Key Vault.
- Monitoring and troubleshooting pipeline executions.

---

## Conclusion

This project demonstrates practical knowledge of **Azure Data Factory and cloud-based data engineering concepts** by implementing an end-to-end Sales Data Integration solution.

It highlights the ability to develop reusable ETL pipelines, implement incremental data processing, manage changing records, and build reliable data integration workflows using Microsoft Azure.

---

## Author

# **P Likith Sai**

Aspiring Data Engineer | 2026 Graduate

**Technical Skills:** Python | SQL | PySpark | Databricks | Azure Data Factory | ADLS Gen2 | Azure Fabric | Apache Spark | Data Modeling | ETL/ELT Pipelines |  Azure Synapse |

---

⭐ If you find this project useful, consider giving this repository a star!
