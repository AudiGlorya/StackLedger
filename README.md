# 🇰🇪 Kenya Tech Job Market Analysis

## Executive Overview
An end-to-end data analytics and engineering project tracking technology roles, skill demands, and live opportunities across Kenya. This project provides a reproducible pipeline from raw data ingestion to a live interactive web dashboard.

## System Architecture
This project implements a complete ELT (Extract, Load, Transform) pipeline:
1. **Data Collection & Preparation:** Python and Pandas used to parse, deduplicate, and validate raw job postings.
2. **Feature Engineering:** Programmatic generation of boolean skill flags (Python, SQL, Cloud) and seniority markers.
3. **Database Storage:** Relational storage using a local SQLite database (`job_market.db`).
4. **Analysis & Presentation:** 
   - Historical analytics queries written in standard SQL.
   - Interactive, high-end SaaS web dashboard deployed via Streamlit.
   - Live external API integration (Remotive API) for real-time remote job discovery.

## Repository Structure
- `/data`: Contains raw seed data, processed CSVs, and the SQLite database.
- `/src`: Contains the Python pipeline scripts (`data_cleaning.py`, `feature_engineering.py`, `load_to_sqlite.py`).
- `/sql`: Contains the database schema (`schema.sql`) and analytical queries (`analysis_queries.sql`).
- `/notebooks`: Contains Jupyter Notebooks for Exploratory Data Analysis (EDA).
- `app.py`: The main Streamlit web application.

## How to Run Locally

**1. Clone the repository and navigate to the directory:**
```bash
git clone [https://github.com/YourUsername/kenya-tech-job-market.git](https://github.com/YourUsername/kenya-tech-job-market.git)
cd kenya-tech-job-market