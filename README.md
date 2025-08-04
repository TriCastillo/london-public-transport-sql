# London Public Transport SQL

A data analysis project exploring trends in London public transport journeys using SQL and Snowflake, based on Transport for London (TfL) data.

---

## Table of Contents

- [Introduction](#introduction)
- [Scenario & Problem Statement](#scenario--problem-statement)
- [Dataset Description](#dataset-description)
- [Actions & Approach](#actions--approach)
- [Screenshots & Examples](#screenshots--examples)
- [Technologies Used](#technologies-used)
- [Project Structure](#project-structure)
- [Results & Insights](#results--insights)
- [Future Work](#future-work)
- [Acknowledgement](#acknowledgement)
- [Contact Information](#contact-information)

---

## Introduction

This repository contains SQL queries and analysis notebooks for investigating public transport usage in London. The project leverages Snowflake as the data warehouse and uses SQL to answer key questions about journey volumes across different transport types.

---

## Scenario & Problem Statement

**Scenario:**  
London is a global city with a complex and busy public transport system managed by Transport for London (TfL). Understanding usage patterns is crucial for planning, investment, and improving services.

**Problem Statement:**  
Analyze TfL journey data to answer:

- Which transport types are most popular?
- What are the peak months for Emirates Airline usage?
- Which years saw the lowest Underground & DLR journeys?

---

## Dataset Description

The dataset is a modified version of TfL's public journey data, available in [data/tfl_journeys_final.csv](data/tfl_journeys_final.csv). It contains:

| Column              | Description                                 | Type    |
| ------------------- | ------------------------------------------- | ------- |
| `MONTH`             | Month (1-12)                                | INTEGER |
| `YEAR`              | Year                                        | INTEGER |
| `DAYS`              | Number of days in the month                 | INTEGER |
| `REPORT_DATE`       | Date of report                              | DATE    |
| `JOURNEY_TYPE`      | Transport type (e.g., Bus, Tram, DLR, etc.) | VARCHAR |
| `JOURNEYS_MILLIONS` | Number of journeys (in millions)            | FLOAT   |

---

## Actions & Approach

1. **Data Loading:**  
   Data is loaded into a Snowflake database (`TFL.JOURNEYS`).

2. **Exploratory Analysis:**  
   Initial queries to understand data structure and completeness.

3. **Key SQL Queries:**

   - [most_popular_transport_types.sql](queries/most_popular_transport_types.sql): Find most popular transport types.
   - [emirates_airline_popularity.sql](queries/emirates_airline_popularity.sql): Find peak months for Emirates Airline.
   - [least_popular_years_tube.sql](queries/least_popular_years_tube.sql): Find years with lowest Underground & DLR usage.

4. **Visualization & Reporting:**  
   Results are visualized and discussed in [notebooks/notebook.ipynb](notebooks/notebook.ipynb).

---

## Screenshots & Examples

### Example Query Output

**Most Popular Transport Types:**
| JOURNEY_TYPE | TOTAL_JOURNEYS_MILLIONS |
|----------------------|------------------------|
| Bus | 24,905.19 |
| Underground & DLR | 15,020.47 |
| Overground | 1,666.85 |
| TfL Rail | 411.31 |
| Tram | 314.69 |
| Emirates Airline | 14.58 |

**Notebook Preview:**

![London](images/london.jpg)
![Tube](images/tube.jpg)

---

## Technologies Used

- **SQL** (Snowflake dialect)
- **Snowflake** (Cloud Data Warehouse)
- **Jupyter Notebook** (Analysis & Visualization)
- **Python** (for notebook execution)
- **CSV** (Data format)

---

## Project Structure

**london-public-transport-sql/**

- **data/**
  - tfl_journeys_final.csv
- **images/**
  - london.jpg
  - tube.jpg
- **notebooks/**
  - notebook.ipynb
- **queries/**
  - emirates_airline_popularity.sql
  - least_popular_years_tube.sql
  - most_popular_transport_types.sql
- README.md

---

## Results & Insights

- **Buses** are the most used transport type by a large margin.
- **Emirates Airline** saw its highest usage in mid-2012, shortly after launch.
- **Underground & DLR** journeys dropped significantly in 2020 and 2021, reflecting the impact of the COVID-19 pandemic.

---

## Future Work

- Integrate more recent data as it becomes available.
- Expand analysis to include other TfL services (e.g., river, taxi).
- Add time series visualizations and predictive modeling.
- Automate data pipeline for regular updates.

---

## Acknowledgement

- Data sourced from [Transport for London](https://data.london.gov.uk/dataset).
- Problem statements and/or datasets in this project were sourced from [DataCamp](https://www.datacamp.com/) real-world projects.

---

## Contact Information

For questions or collaboration opportunities, please contact:

**Reynaldo III Castillo**

- **Email:** reynaldoiii.castillo@gmail.com
- **LinkedIn:** [linked.com/reynaldo-iii-castillo](https://www.linkedin.com/in/reynaldo-iii-castillo-975120303)

---
