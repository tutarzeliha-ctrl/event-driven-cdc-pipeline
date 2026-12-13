# event-driven-cdc-pipeline

My first change data capture (CDC) setup: PostgreSQL changes are captured by Debezium through logical replication and published to Kafka. [realtime-cdc-lakehouse](https://github.com/tutarzeliha-ctrl/realtime-cdc-lakehouse) builds on it with a transactional consumer, tests, dbt models and monitoring.

## What it does

```text
producer.py ──INSERT──> PostgreSQL (wal_level=logical)
                              │ Debezium (pgoutput)
                              ▼
                        Kafka topic postgres_cedb.public.customers ──> consumer.py (prints each event)

app.py (Streamlit) ──polls PostgreSQL directly──> customers table
```

- `docker-compose.yml`: PostgreSQL 15 with logical replication, Zookeeper, Kafka, Debezium Connect 2.4.
- `connector-config.json`: Debezium PostgreSQL connector for `public.customers`.
- `producer.py`: inserts 10 fake customers every 2 seconds.
- `consumer.py`: reads the Debezium topic and prints each change with its type (insert, update, delete).
- `app.py`: Streamlit page that lists new rows. It reads the `customers` table in PostgreSQL by increasing `id`; it does not read Kafka.

## Run (Windows PowerShell)

```powershell
docker compose up -d
docker exec -it cdc_postgres psql -U postgres -d cedb -c "CREATE TABLE IF NOT EXISTS customers (id SERIAL PRIMARY KEY, first_name VARCHAR(50), last_name VARCHAR(50), email VARCHAR(100));"
Invoke-RestMethod -Method Post -Uri http://localhost:8083/connectors -ContentType "application/json" -InFile connector-config.json
python -m venv .venv; .\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
python consumer.py      # terminal 1: prints Debezium events
python producer.py      # terminal 2: writes rows
```

`app.py` reads its connection string from Streamlit secrets (`url`). Locally, create `.streamlit/secrets.toml` with `url = "postgresql://postgres:postgres@localhost:5432/cedb"` (not committed), then run `streamlit run app.py`.

## Limits

- The dashboard reads PostgreSQL, not the Kafka stream, so it shows inserts only, not updates or deletes.
- The hosted Streamlit page has no database behind it; it shows how to run the demo locally.
- No tests, no offset handling beyond Kafka's auto-commit, and latency was not measured.
- One broker, one connector, local Docker only, synthetic data.
