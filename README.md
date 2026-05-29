# F1 ETL Pipeline

ETL pipeline built with PySpark and Databricks using the Medallion Architecture (Bronze → Silver → Gold).

## Project Overview
This project processes Formula 1 data from the OpenF1 API, combining race information 
with historical weather data from the Open-Meteo API, organized in a Medallion Architecture.

## Architecture
- **Bronze** → Raw data ingested directly from APIs
- **Silver** → Cleaned, typed and normalized data
- **Gold** → Analytical tables ready for business analysis

## Tech Stack
- Python / PySpark
- Databricks (Serverless)
- Delta Lake
- SQL

## Notebooks
| Notebook | Description |
|---|---|
| 01_bronze | Ingest raw data from OpenF1 and Open-Meteo APIs |
| 02_silver | Data cleaning, typing and normalization |
| 03_gold | Analytical tables and SQL analysis |

## Data Sources
- [OpenF1 API](https://api.openf1.org) — Free and open F1 data (no API key required)
- [Open-Meteo API](https://open-meteo.com) — Free historical weather data (no API key required)

## Gold Tables
- **gp_weather_conditions** → Grand Prix results combined with weather conditions (2023 vs 2024)
- **drivers_by_team** → Drivers per team in the 2024 season

## Notes
- The OpenF1 API covers data from 2023 onwards
- Weather analysis focuses on 2023 and 2024 — the most recent complete seasons available
- The Chinese Grand Prix and Emilia Romagna Grand Prix (Imola) only appear in 2024 due to cancellations in 2023
