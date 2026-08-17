# Enterprise Real-Time Clickstream Analytics Platform

Simulates how companies like Amazon or Netflix process user clickstream events in real time — from event generation through Kafka, PySpark Structured Streaming, a Bronze/Silver/Gold Delta Lake on S3, to a live Streamlit dashboard.

> Status: 🚧 Under active development. Phase 0 (setup) complete.

## Architecture
```
Python Event Generator
        |
   Apache Kafka
        |
PySpark Structured Streaming (Databricks)
        |
Delta Lake: Bronze -> Silver -> Gold (Amazon S3)
        |
   Streamlit Dashboard
```

## Tech Stack
Python, Faker, Apache Kafka, Docker, Databricks Community Edition, PySpark Structured Streaming, Delta Lake, Amazon S3, Streamlit, Plotly.

## Project Structure
```
clickstream-analytics-platform/
├── docker-compose.yml       # Local Kafka + Kafka UI
├── .env.example             # Config template (copy to .env, never commit .env)
├── event_generator/         # Simulates realistic user click events
├── spark_jobs/               # Bronze / Silver / Gold Spark Structured Streaming jobs
├── dashboard/                # Streamlit live analytics dashboard
└── docs/                     # Architecture diagrams, notes
```

## How to Run
_(Will be filled in as each phase is built.)_

## Development Phases
- [x] Phase 0 — Environment & repo setup
- [ ] Phase 1 — Python event generator
- [ ] Phase 2 — Kafka setup (Docker)
- [ ] Phase 3 — Local sanity check
- [ ] Phase 4 — Bronze layer (raw ingestion)
- [ ] Phase 5 — Silver layer (cleaning/validation)
- [ ] Phase 6 — Gold layer (business metrics)
- [ ] Phase 7 — S3 + Delta Lake wiring
- [ ] Phase 8 — Streamlit dashboard
- [ ] Phase 9 — Production readiness (tests, CI, monitoring)
- [ ] Phase 10 — Portfolio polish (docs, demo, resume bullets)
