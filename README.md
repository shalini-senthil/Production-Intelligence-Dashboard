# Production Intelligence Dashboard

## Project Overview 
This Power BI-based dashboard analyses UK Continental Shelf (UKCS) oil and gas production data for the period 2023–2025. The project transforms publicly available production and field reference data into a structured data model to support the analysis of production performance across fields, products and reporting periods.

## Project Objectives 
- Consolidate production data from multiple source files. 
- Transform and structure the data using Power Query. 
- Develop a dimensional data model using fact and dimension tables. 
- Analyse production trends across the 2023–2025 reporting period. 
- Present production information through interactive Power BI reports.

## Data Sources 
The project uses publicly available data from the North Sea Transition Authority (NSTA).

Source datasets:
- UKCS hydrocarbon field production reports (PPRS points, WGS84). 
- UKCS petroleum production data by field (ED50). 
- UKCS petroleum production data by well (ED50). 

The original source files are not included in this repository. Please refer to the NSTA website for the datasets and applicable reuse terms.

## Tools and Technologies 
- Microsoft Power BI
- Power Query (M) 
- DAX 
- Power BI Project format (PBIP) 
- Git and GitHub

## Data Model 
The semantic model includes the following tables: 
Analytical Tables 
- Fact Production 
- Dim Field 
- Dim Product
- Dim Date 

Supporting Table 
- Refresh Control

## Repository Structure 
- `Production Intelligence Dashboard.Report/` – Power BI report definition and visual configurations. 
- `Production Intelligence Dashboard.SemanticModel/` – Semantic model, tables, relationships and Power Query expressions.
- `Production Intelligence Dashboard.pbip` – Power BI project file. 
- `Production Intelligence Dashboard.png` – Report preview.

## Setup and Refresh 
- Download the required source datasets from the NSTA. 
- Place the source files in a local folder. 
- Open the Power BI project using the `.pbip `file. 
- In Power BI Desktop, update the SourceFolder parameter to point to the folder containing the downloaded source files. 
- Refresh the data. 
Note: The original source files are excluded from this repository. Users must configure their own local source folder before refreshing the project.

## Report Preview
![Production Intelligence Dashboard](Production%20Intelligence%20Dashboard.png)


## Data Attribution
Data source: North Sea Transition Authority (NSTA).

The source datasets are publicly available from the NSTA. Please check the applicable licensing and reuse conditions before redistributing the original datasets.