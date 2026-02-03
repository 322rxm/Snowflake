# Snowflake Mini-Masters (SQL + R)

> **README.md**  
> Inspired by the Open Source Data Science Masters (circa 2015)

A focused, hands-on learning path to become productive in **Snowflake** using **SQL and R**, centered on **real-life analytics problems** (no Python, no Snowpark).

---

## 🎯 Objective
By completing this mini-masters, you will be able to:

- Confidently navigate and architect a Snowflake environment
- Load, model, and query real-world datasets using Snowflake SQL
- Perform scalable analytics from **R** using DBI + dbplyr
- Deliver a **real-life project** using real estate data that mirrors professional BI and analytics work

---

## 🧱 Module 0 — Environment Setup (Required)

**Outcome:** You have a safe, cost-controlled Snowflake sandbox suitable for daily practice.

### Tasks
- Create a Snowflake **Free Trial** account
- Configure the following objects:
  - Database: `LEARNING_DB`
  - Schemas: `RAW`, `STAGING`, `ANALYTICS`
  - Warehouse: `LEARNING_WH`
- Set a **Resource Monitor** to prevent accidental spend

### Deliverables
- SQL script that creates all databases, schemas, and warehouse
- Notes or screenshots documenting successful setup

---

## 📚 Module 1 — Snowflake Fundamentals

**Outcome:** You understand how Snowflake actually works beyond surface-level SQL.

### Topics
- Snowflake architecture (storage vs. compute)
- Virtual warehouses and scaling behavior
- Micro-partitions and pruning
- Time Travel and Fail-safe

### Resources
- Snowflake **Level Up** (free learning path)

### Exercises
- Scale a warehouse up and down and compare query execution times
- Demonstrate Time Travel by recovering a dropped or modified table

---

## 🛠️ Module 2 — Core Data Warehousing Skills

**Outcome:** You can load, structure, and validate data the way Snowflake is used in real organizations.

### Topics
- Internal and external stages
- File formats (CSV, JSON)
- `COPY INTO` patterns and error handling
- Basic performance awareness

### Resources
- Snowflake Hands-On Essentials: **Data Warehousing Workshop**

### Exercises
- Load a CSV dataset into the `RAW` schema
- Validate row counts, null rates, and data types
- Transform and move cleaned data into `STAGING`

---

## 🧮 Module 3 — SQL for Analytics in Snowflake

**Outcome:** You write efficient, analytics-grade SQL suitable for large datasets.

### Topics
- Window functions
- Aggregations at scale
- Date handling and time-series analysis
- Cost and performance monitoring via system views

### Exercises
- Compute rolling 3-month and 12-month metrics
- Create reusable analytics views in the `ANALYTICS` schema
- Inspect `QUERY_HISTORY` for cost and execution patterns

---

## 📊 Module 4 — R + Snowflake Integration

**Outcome:** You perform analytics from R while pushing computation down to Snowflake.

### R Stack
- `DBI`
- `odbc`
- `dplyr`
- `dbplyr`

### Topics
- ODBC connection configuration
- Lazy evaluation and SQL pushdown
- Collecting only final, aggregated results into R

### Exercises
- Connect to Snowflake from R using DBI
- Query Snowflake tables with `dplyr`
- Use `show_query()` to inspect generated SQL

---

## 🏘️ Module 5 — Real-Life Project: Real Estate Analytics

**Outcome:** You deliver an end-to-end analytics project using real data and realistic workflows.

### Project Theme
**Residential Real Estate Trends by Geography**

### Example Data Sources
- County property tax roll (CSV)
- Census / ACS housing data
- Optional: Snowflake Marketplace demographic data

### Work Performed in Snowflake
- Load raw datasets into `RAW`
- Normalize property and transaction tables
- Create analytics views including:
  - Median sale price
  - Price per square foot
  - Turnover rate
  - Year-over-year change

### Work Performed in R
- Query analytics views via DBI
- Perform trend and comparative analysis
- Visualize results using `ggplot2`

### Deliverables
- SQL scripts (DDL and transformations)
- R scripts or notebooks
- A clear explanation of assumptions, methodology, and insights

---

## 📁 Suggested Repository Structure

```text
snowflake-mini-masters/
├── sql/
│   ├── setup.sql
│   ├── load_raw.sql
│   ├── transformations.sql
│   └── analytics_views.sql
├── r/
│   ├── connect.R
│   ├── analysis.R
│   └── visualization.R
├── data/
│   └── README.md
├── docs/
│   └── architecture.md
└── README.md
```

---

## ⏱️ Suggested Timeline

| Week | Focus |
|-----:|------|
| 1 | Setup and fundamentals |
| 2 | Data loading and warehousing |
| 3 | Analytics SQL |
| 4 | R integration |
| 5–6 | Real-life project |

---

## ✅ Completion Criteria

You are "done" when you can:

- Rebuild the Snowflake environment from scratch
- Load a new dataset confidently without referencing tutorials
- Answer a real business question using Snowflake + R
- Explain your cost, performance, and modeling decisions

---

## 🧠 Why This Matters

This project demonstrates:
- Cloud data warehousing competency
- Cost-aware analytics thinking
- Strong SQL foundations
- Practical R usage against enterprise-scale data
- Applied domain knowledge in real estate

---

*This README is intentionally designed to mirror how Snowflake is used on real BI and analytics teams — not toy examples.*

