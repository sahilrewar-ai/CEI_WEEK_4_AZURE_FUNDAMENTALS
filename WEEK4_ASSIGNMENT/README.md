# Azure Cloud Fundamentals and Data Pipeline using Azure Data Factory

## Objective
Build an end-to-end data pipeline using Azure Blob Storage and Azure Data Factory (ADF) to read a CSV file, validate metadata, and copy it to a destination container.

## Services Used
- Azure Resource Group
- Azure Storage Account
- Azure Blob Storage
- Azure Data Factory (ADF)

## Dataset
- **Sample - Superstore.csv**
- Source: Kaggle Superstore Dataset

## Project Workflow
- Created a Resource Group.
- Created a Storage Account.
- Created **source** and **destination** Blob containers.
- Uploaded the CSV file to the source container.
- Created Azure Data Factory.
- Configured Linked Service and Datasets.
- Built a pipeline using **Get Metadata** and **Copy Data** activities.
- Executed the pipeline successfully.
- Verified the copied file in the destination container.

## Expected Output
- Pipeline executed successfully.
- Metadata validated.
- Data copied to the destination container.

## Screenshots
- Resource Group & Storage Account
- Blob Containers & Uploaded CSV
- Azure Data Factory
- Linked Service & Datasets
- Pipeline (Get Metadata + Copy Data)
- Pipeline Execution (Succeeded)
- Destination Container (Output File)

## Conclusion
This project demonstrates the implementation of an end-to-end data pipeline using Azure Blob Storage and Azure Data Factory. It covers resource creation, storage management, metadata validation, data movement, and pipeline monitoring in Azure.

## Author
**Name:** SAHIL REWAR 
