<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f3d1f,50:1b6b3a,100:2ecc71&height=220&section=header&text=Hi,%20I'm%20Reham%20Essa%20%F0%9F%91%8B&fontSize=40&fontColor=ffffff&fontAlignY=38&desc=Data%20Engineer%20%C2%B7%20BI%20Developer%20%C2%B7%20Analytics%20Engineer&descAlignY=58&descSize=18&animation=fadeIn" width="100%" alt="Hi, I'm Reham Essa — Data Engineer, BI Developer, Analytics Engineer"/>

<sub>I build the data behind the numbers teams trust — from the pipeline to the dashboard.</sub>

<br/><br/>

![Profile Views](https://komarev.com/ghpvc/?username=rehamessa&color=2ecc71&style=for-the-badge&label=PROFILE+VIEWS)
![Followers](https://img.shields.io/github/followers/rehamessa?color=2ecc71&style=for-the-badge&label=FOLLOWERS)

</div>

<br/>

## 🧑‍💻 About Me

Data Engineer and BI Developer based in Cairo, with 3+ years in data and analytics. At **Raya CX** I lead the data work for a major client account: performance dashboards for the support operation, the data models behind them, and who gets to see what.

I started on the reporting layer and kept moving down the stack, because most wrong numbers start well before the dashboard. Today I work end to end: ingesting data from APIs, orchestrating pipelines, transforming and testing it with dbt, modeling it, and building the Power BI layer on top.

**Microsoft Certified** in Fabric Data Engineering (DP-700) and Power BI (PL-300). Top performer twice in 2026.

<br/>

## 🚀 Featured Projects

### 🏠 Airbnb Analytics Pipeline — Snowflake & dbt
`Snowflake` `dbt` `Dagster` `DuckDB` `GitHub Actions` `Power BI`

Raw Airbnb data loaded into Snowflake and modeled with dbt through staging, core and mart layers, using incremental and microbatch models, SCD Type 2 snapshots and Python models. The same code also runs locally on DuckDB. Orchestrated with Dagster, with Slim CI on every pull request.

> **Quality bar:** 130+ automated tests (unit tests, dbt_expectations), and the project passes `dbt_project_evaluator` with **0 warnings** and **100%** documentation and test coverage. A Pipeline Health page in Power BI is built from dbt run results.

### 📺 [YouTube Channel Analytics Platform](https://github.com/rehamessa/youtube-etl-pipeline)
`Python` `Airflow` `Docker` `PostgreSQL` `Soda` `GitHub Actions` `Power BI`

An automated pipeline that pulls daily video and engagement data from the YouTube Data API into a PostgreSQL warehouse, orchestrated by 4 Airflow DAGs in Docker. Points at any channel by changing one config variable, with Soda checks and CI/CD keeping the daily numbers honest.

> **Finding:** total views grew **14%**, while views *per video* fell **26%** as upload frequency rose. More content was not more reach. Across 283M+ views, 20+ minute videos drew **2×** the views, and Arabic title topics were clustered with TF-IDF + KMeans to compare reach by subject.

### 🛒 Retail Sales & Customer Analytics
`SQL Server` `T-SQL` `Power BI` `DAX`

A Medallion architecture in SQL Server over 18 months of data from 40 branches. 11 logged data quality issues were fixed in T-SQL clean views so every figure reconciles to source. Star schema, RFM segmentation, cohort retention, like-for-like growth, and promotion uplift against a 28-day baseline, with region-level RLS in Power BI.

> **Finding:** the headline growth of **+11.5%** was only **+5.9%** in comparable stores. New branches were flattering the total. **12%** of customers drive **28%** of sales.

<br/>

## 🧠 How I Work

* **A KPI is a definition before it is a number.** Two teams can report the same SLA and mean different things, so I agree on what counts, what is excluded, and the time window before writing any DAX.
* **Headline numbers hide things.** Total growth can hide flat stores, and total views can hide falling reach. I report the comparison that answers the real question, not the one that looks best.
* **Data quality is tested, not hoped for.** Issues are logged, traced to the source, fixed in the transformation layer, and checked automatically on every run.
* **If it is built by hand twice, automate it.** Automating Billable Hours & FTE reporting with Power Query and VBA cut manual processing time by 40%.
* **Access is part of the design.** Row-Level Security is part of the model from day one, so every stakeholder sees exactly their slice.

**Operations metrics I work with:** `AHT` · `SLA` · `CSAT` · `FCR` · `Adherence` · `Occupancy` · `Utilization` · `Productivity`

<br/>

## 🛠️ Tech Stack

**Data Engineering**

![dbt](https://img.shields.io/badge/DBT-0b5345?style=for-the-badge&logo=dbt&logoColor=white)
![Snowflake](https://img.shields.io/badge/SNOWFLAKE-145a32?style=for-the-badge&logo=snowflake&logoColor=white)
![Microsoft Fabric](https://img.shields.io/badge/MICROSOFT%20FABRIC-1e8449?style=for-the-badge)
![Apache Airflow](https://img.shields.io/badge/APACHE%20AIRFLOW-196f3d?style=for-the-badge&logo=apacheairflow&logoColor=white)
![Dagster](https://img.shields.io/badge/DAGSTER-0e6251?style=for-the-badge)
![Docker](https://img.shields.io/badge/DOCKER-117864?style=for-the-badge&logo=docker&logoColor=white)
![SSIS](https://img.shields.io/badge/SSIS-0b5345?style=for-the-badge)

**Data Quality & DevOps**

![dbt tests](https://img.shields.io/badge/DBT%20TESTS-145a32?style=for-the-badge)
![Soda](https://img.shields.io/badge/SODA%20DATA%20QUALITY-1e8449?style=for-the-badge)
![GitHub Actions](https://img.shields.io/badge/GITHUB%20ACTIONS-196f3d?style=for-the-badge&logo=githubactions&logoColor=white)
![Git](https://img.shields.io/badge/GIT-0e6251?style=for-the-badge&logo=git&logoColor=white)

**BI & Analytics**

![Power BI](https://img.shields.io/badge/POWER%20BI-2ecc71?style=for-the-badge)
![DAX](https://img.shields.io/badge/DAX-27ae60?style=for-the-badge)
![Power Query](https://img.shields.io/badge/POWER%20QUERY-1e8449?style=for-the-badge)
![Excel](https://img.shields.io/badge/EXCEL%20%2F%20VBA-196f3d?style=for-the-badge)
![SSRS](https://img.shields.io/badge/SSRS-0e6251?style=for-the-badge)

**Databases & Languages**

![SQL Server](https://img.shields.io/badge/SQL%20SERVER-0e6251?style=for-the-badge)
![PostgreSQL](https://img.shields.io/badge/POSTGRESQL-117864?style=for-the-badge&logo=postgresql&logoColor=white)
![DuckDB](https://img.shields.io/badge/DUCKDB-145a32?style=for-the-badge&logo=duckdb&logoColor=white)
![Python](https://img.shields.io/badge/PYTHON-1e8449?style=for-the-badge&logo=python&logoColor=white)

<br/>

## 🌱 Currently Learning

Database internals and query optimization (indexes, execution plans, statistics) · PySpark & Databricks

<br/>

## 🏅 Certifications

[![DP-700](https://img.shields.io/badge/DP--700-FABRIC%20DATA%20ENGINEER%20ASSOCIATE-0b5345?style=for-the-badge)](https://learn.microsoft.com/en-us/users/rehamessa-1088/credentials/bb49daa5a2c5bd85)
[![PL-300](https://img.shields.io/badge/PL--300-POWER%20BI%20DATA%20ANALYST-1e8449?style=for-the-badge)](https://learn.microsoft.com/en-us/users/rehamessa-1088/credentials/9faeda937809e0cb)

<br/>

## 📬 Let's Connect

<div align="center">

[![LinkedIn](https://img.shields.io/badge/LINKEDIN-2ecc71?style=for-the-badge)](https://www.linkedin.com/in/reham-essa-/)
[![Email](https://img.shields.io/badge/EMAIL-27ae60?style=for-the-badge&logo=gmail&logoColor=white)](mailto:rehamessa96@gmail.com)

</div>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:2ecc71,100:0f3d1f&height=100&section=footer" width="100%" alt=""/>
