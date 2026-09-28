# ⚡ Real-Time Event-Driven CDC Dashboard

[![Open in Streamlit](https://static.streamlit.io/badges/streamlit_badge_black_white.svg)](https://event-driven-cdc-pipeline-l9eruccmhgzpvsl5fnabh4.streamlit.app/)

> **Note:** The live dashboard on Streamlit Cloud requires the local streaming infrastructure (PostgreSQL CDC, Kafka, Debezium) running on `localhost`. Please follow the setup instructions below to run the complete pipeline locally.

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Apache Kafka](https://img.shields.io/badge/Apache_Kafka-231F20?style=for-the-badge&logo=apache-kafka&logoColor=white)
![Debezium](https://img.shields.io/badge/Debezium-FF4F00?style=for-the-badge&logo=debezium&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Python](https://img.shields.io/badge/Python_3.12-3776AB?style=for-the-badge&logo=python&logoColor=white)

An enterprise-grade real-time Change Data Capture (CDC) and event-driven streaming architecture built with PostgreSQL, Debezium, Apache Kafka, and Streamlit.

---

## 🏗️ Architecture Overview

```text
PostgreSQL (WAL / cedb) ──Logical Replication──> Debezium Connect ──JSON Stream──> Apache Kafka ──Real-time Polling──> Streamlit Dashboard
🛠️ Tech Stack & Project StructureDatabase: PostgreSQL (cedb) configured with logical replication (wal_level=logical)Change Data Capture: Debezium ConnectEvent Broker: Apache Kafka & ZookeeperFrontend / Visualization: Streamlit (Real-time live monitoring dashboard)Scripts & Orchestration: producer.py, consumer.py, docker-compose.yml🚀 Key FeaturesLog-Based CDC: Zero-impact real-time data capture directly from PostgreSQL Write-Ahead Logs (WAL) without querying operational tables.Event-Driven Streaming: Low-latency event streaming via Apache Kafka brokers and Debezium connectors.Live Operational Dashboard: Real-time visualization tracking incoming transactional changes with sub-second latency (<1sec Latency).⚙️ Overcoming Engineering ChallengesBuilding reliable distributed CDC pipelines involves complex synchronization and configuration hurdles. Here is how key infrastructure challenges were addressed:StageChallengeSolution1. Database WAL ConfigurationEnabling logical replication on PostgreSQL without breaking existing transactional constraints.Configured wal_level=logical and established dedicated publication/replication slots for Debezium.2. Connector SynchronizationManaging asynchronous JSON event parsing and REST API connector registration timing.Implemented robust connector configuration files (connector-config.json) and automated startup health checks.3. Stream VisualizationBridging high-throughput Kafka streaming events with real-time UI polling states.Optimized Streamlit state management and polling loops to render live database mutations instantly.🔧 Getting StartedStart Infrastructure:Bashdocker-compose up -d
Initialize Database Table:Bashdocker exec -it cdc_postgres psql -U postgres -d cedb -c "CREATE TABLE IF NOT EXISTS customers (id SERIAL PRIMARY KEY, first_name VARCHAR(50), last_name VARCHAR(50), email VARCHAR(100));"
Run the Streamlit Dashboard:Bashstreamlit run app.py
Simulate Live Data Feed:Bashpython producer.py
Created by Zeliha Tutar