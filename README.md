# Hi, I’m Yeoreum Song 👋
**Data Engineer — Pipeline Reliability & Operations**

I build data pipelines with a focus on **failure recovery**, **observability**, and **operational correctness** in real-world execution environments.

---

## 🛠 Technical Stack
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=postgresql&logoColor=white)
![Airflow](https://img.shields.io/badge/Airflow-017CEE?style=flat-square&logo=apache-airflow&logoColor=white)
![dbt](https://img.shields.io/badge/dbt-FF694B?style=flat-square&logo=dbt&logoColor=white)
![Kafka](https://img.shields.io/badge/Kafka-231F20?style=flat-square&logo=apache-kafka&logoColor=white)
![Snowflake](https://img.shields.io/badge/Snowflake-29B5E8?style=flat-square&logo=snowflake&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazon-aws&logoColor=white)
![GCP](https://img.shields.io/badge/GCP-4285F4?style=flat-square&logo=google-cloud&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)

---

## 📂 Engineering Projects

### 1. Upbit Real-Time & Batch Data Pipeline
*Auto-recovering ingestion pipeline for real-time and batch cryptocurrency market data.*
[**[View Repository]**](https://github.com/DE7-team6-final/upbit-data-pipeline)

* **The Engineering:** Operated long-running WebSocket consumers handling trade and ticker streams; candle data processed via batch pipelines.
* **The Fix:** Diagnosed consumer downtime caused by manual process execution; migrated to **Linux-managed services (Systemd)** to enable auto-restart.
* **The Output:** Built Silver/Gold aggregation layers in Snowflake for downstream analytics.

**Stack:** Python, Kafka, Airflow, dbt, Snowflake, AWS EC2, GCP Compute Engine.

---

### 2. Economic Data Warehouse
*Team-based pipeline integrating macro-economic datasets.*
[**[View Repository]**](https://github.com/DE7-Team8-8bit/economy-etl)

* **The Engineering:** Ingested NASDAQ, S&P 500, and crypto data via Airflow.
* **The Quality:** Implemented **dbt tests** to block bad data and added **Slack alerts** to surface abnormal volatility immediately.

**Stack:** Python, Airflow, dbt, Snowflake, Slack API.

---

### 3. KMA Weather Data Lake
*Serverless batch processing pipeline.*
[**[View Repository]**](https://github.com/DE7-2nd/KMA-Data-Viz)

* **The Architecture:** S3 Raw Staging → Snowflake Loading → Preset Visualization.
* **The Goal:** Optimized for cost by utilizing S3 as a staging layer before warehouse compute.

**Stack:** Python, AWS S3, Snowflake, Preset.

---

## 📚 Continuous Learning (TIL)
I maintain a daily log of technical challenges, specifically focusing on **pipeline failures** and **infrastructure debugging**.
> **[👉 Visit my TIL Repository](https://github.com/yeoreums/TIL)**

---

## 📬 Contact
* **LinkedIn:** [linkedin.com/in/yeoreumsong](https://linkedin.com/in/yeoreumsong)
* **Email:** yeoreum.mail@gmail.com
