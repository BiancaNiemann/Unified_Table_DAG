# 🗺️ Unified POI Data Pipeline  
### Internship Project — Webeet.io (2 Months)

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=for-the-badge&logo=postgresql&logoColor=white)
![Airflow](https://img.shields.io/badge/Apache_Airflow-017CEE?style=for-the-badge&logo=apache-airflow&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)

---

## 🎯 Project Overview
This project implements a **data validation, unification, and spatial enrichment pipeline** that consolidates **Point of Interest (POI)** data from multiple source tables into a single, unified database table for **Berlin**.

The pipeline ensures data quality, standardizes schemas across layers (bus stops, galleries, markets, etc.), and enriches POIs with **nearest-neighbor geographic relationships**.  
The entire workflow is orchestrated using **Apache Airflow**.

---

## 🛠️ Tools & Technologies

### 💻 Languages & Libraries
- Python  
- pandas  
- geopandas  

### 🗄️ Databases & Spatial Tools
- PostgreSQL  
- PostGIS (geometry handling & spatial queries)  
- GIST indexes (spatial indexing)

### ⚙️ Orchestration
- Apache Airflow (DAG-based workflow scheduling)

### 🐳 Containerization
- Docker (containerized Airflow, PostgreSQL, and dependencies)

---

## 🔄 What This Pipeline Does

### High-Level Process
1. ✅ **Validates** all source tables against schema and data quality rules  
2. 🚫 **Excludes** invalid tables and logs detailed failure reasons  
3. 🔗 **Combines** all valid POI layers into a single unified table  
4. 📍 **Enriches** data with nearest POI relationships for selected layers  
5. 🧾 **Logs** processed tables for traceability and monitoring  

---

## 🧱 Pipeline Architecture

### Step 1: Data Validation & Exclusion  
**Function:** `create_exclude_table`

**Purpose:**  
Ensure only high-quality tables enter the unified pipeline.

**Validation checks include:**
- Required columns present  
- Correct data types (e.g. numeric latitude/longitude)  
- Non-null constraints  
- Primary key validation (`id`)  
- Foreign key integrity (`district_id`)  

❌ Tables that fail validation are logged in `excluded_tables_log` with detailed reasons and skipped in later steps.

---

### Step 2: Unified Table Setup  
**Function:** `create_unified_processed_tables`

**Purpose:**  
Prepare clean destination tables for unified POI data.

**Creates:**
- `unified_pois` — consolidated POI dataset  
- `processed_tables_log` — tracks successfully processed tables  

**Key columns in `unified_pois`:**
- `poi_id` – unique identifier (table prefix + original id)  
- `name`  
- `layer` – POI type (source table name)  
- `district` / `neighborhood` metadata  
- `latitude`, `longitude`, `geometry`  
- `attributes` – extra fields stored as JSON  
- `nearest_pois` – spatial relationships stored as JSON  

---

### Step 3: Data Ingestion & Spatial Enrichment  
**Function:** `insert_new_tables`

**What happens here:**

- Identifies valid source tables from the `berlin_source_data` schema  
- Standardizes geometry to **SRID 4326**  
- Merges all POI layers into `unified_pois`  
- Packages non-standard columns into a JSON `attributes` field  

#### 📍 Nearest Neighbor Calculation
For **long-term rental listings**, the pipeline:
- Calculates the nearest POI from each other layer  
- Stores distance and location details  
- Saves results as JSON using **GIST-indexed spatial queries**

This enables questions like:
> *“What amenities are closest to this rental?”*

---

## 🖼️ Pipeline Flow Diagram
```mermaid
flowchart TD
    A[Source POI Tables] --> B[Validation & Exclusion]
    B --> C[Unified Table Creation]
    C --> D[Data Ingestion]
    D --> E[Spatial Enrichment]
    E --> F[Unified POI Dataset]
```

## 🗄️ Database Schema

### Source Schema: `berlin_source_data`
Individual POI layers such as:
- `bus_stops`
- `galleries`
- `food_markets`
- `long_term_listings`
- etc.

### Output Tables
- `unified_pois` — consolidated POI dataset  
- `excluded_tables_log` — validation failures  
- `processed_tables_log` — successfully processed tables  

---

## ⚙️ Orchestration with Apache Airflow

- Implemented as a **DAG (Directed Acyclic Graph)**
- Each pipeline step runs as a `PythonOperator`
- Tasks execute sequentially with clear dependencies

**Schedule:** Weekly  
**Start Date:** November 1, 2025  
**Tags:** berlin, poi, postgres, spatial  

---

## 🚨 Error Handling & Monitoring

- Pipeline stops on task failure
- Detailed logs available in the Airflow UI
- Excluded and processed tables tracked explicitly for transparency

---

## 🚀 Future Improvements

- Retry logic for transient failures
- Post-ingestion data quality checks
- Summary statistics & reporting tables
- Email or Slack notifications on pipeline status

---

## 📌 Highlights

- Robust schema validation and exclusion logic
- Unified, scalable POI data model
- Efficient spatial querying using PostGIS & GIST indexes
- Fully automated and reproducible workflow with Airflow

