# KenxAI: Comprehensive Project & Architecture Analysis

## 1. Executive Summary
KenxAI is an advanced AI-powered Site Reliability Engineering (SRE) Copilot platform. Its primary goal is to ingest alerts from various monitoring tools (Auvik, Meraki, N-Central), normalize them into a unified format, store them for high-performance analytics, and provide an intelligent Chatbot interface (RAG pipeline) to help SREs diagnose and resolve incidents based on historical data. It also includes an ML component to predict SLA breaches.

---

## 2. High-Level Architecture
The system employs a Medallion Architecture (Bronze, Silver, Gold/Warehouse) for data processing, coupled with a modern React frontend and a Python FastAPI backend.

```mermaid
graph TD
    A[Alert Sources: Auvik, Meraki, N-Central] -->|Webhook/JSON/XML| B(FastAPI Backend: /webhook)
    B -->|Raw Payloads| C[(PostgreSQL: Bronze Alerts)]
    C -->|bronze_to_silver.py| D[(PostgreSQL: Silver Alerts)]
    D -->|silver_to_warehouse.py| E[(DuckDB: Gold/Warehouse)]
    
    E -->|Analytics Queries| F(FastAPI Backend /api/v1/)
    F -->|JSON Data| G[Next.js Frontend Dashboards]
    
    H[Historical Runbooks & Incidents] -->|rag_pipeline.py| I[(Pinecone Vector DB)]
    G <-->|User Queries /api/chat| J(FastAPI + LangChain RAG)
    J <-->|Top 1 Similarity Search| I
    J <-->|HuggingFace LLM| K[Qwen/Llama3 Model]
    
    E -->|Incident Data| L(SLA Prediction ML Model)
    L -->|Risk Scores| G
```

---

## 3. Detailed Component Breakdown

### A. Data Ingestion & Medallion Pipeline
**1. Simulator (`sim/simulator.py`)**
- A robust Python script that generates realistic, randomized alert payloads mimicking Auvik (JSON), Meraki (JSON), and N-Central (XML).
- Includes logic for simulating duplicate storms, automatic resolutions (cleared alerts), and cascading network failures.

**2. Bronze Layer (Raw Ingestion)**
- FastAPI exposes endpoints like `/webhook/auvik`.
- It accepts the raw payload and immediately dumps it (as JSON or XML) into the `bronze_alerts` PostgreSQL table with a `pending` status. This ensures no data is lost even if downstream parsing fails.

**3. Silver Layer (Normalization & Deduplication)**
- Script: `backend/app/services/bronze_to_silver.py` (and `normalizer.py`)
- Reads pending Bronze records. Parses disparate JSON/XML schemas into a unified canonical schema (Silver).
- **Deduplication:** Uses a `fingerprint` hash within a 5-minute rolling window to detect duplicate alerts (like Meraki duplicate storms). If found, it increments a `duplicate_count` rather than creating a new alert.

**4. Gold Layer / Warehouse (DuckDB Analytics)**
- Script: `backend/app/services/silver_to_warehouse.py`
- Transforms the flat Silver table into a **Star Schema** optimized for fast analytics.
- Creates Dimension tables (`dim_source`, `dim_customer`, `dim_device`, `dim_alert_type`, `dim_time`) and a Fact table (`fact_alert_events`).
- **DuckDB Postgres Extension:** Uses `connect_duckdb_postgres.py` to allow DuckDB to query live Postgres tables directly, acting as a high-speed analytical query engine on top of relational data.

### B. AI & RAG Pipeline (`chat-kenex/rag_pipeline.py`)
The AI Copilot uses LangChain to provide answers grounded strictly in historical incident documents.
- **Document Loading:** Ingests PDF/TXT runbooks and past incident reports.
- **Chunking:** Uses `RecursiveCharacterTextSplitter` (800 chars, 150 overlap).
- **Embedding:** Uses HuggingFace's `BAAI/bge-small-en-v1.5` for accurate vector embeddings.
- **Vector Store:** Stores embeddings in **Pinecone** Serverless.
- **Retrieval constraint rule:** The retriever is intentionally limited to `k=1` (fetching only the single most relevant incident) to prevent the LLM from hallucinating or combining unrelated incidents.
- **LLM:** Uses HuggingFace Inference Endpoints (fallback series: Zephyr -> Qwen2.5-72B -> Llama3).
- **System Prompt:** Heavily engineered to enforce a strict output structure: Summary, Root Cause, Resolution Steps, Escalation Advice, and exactly ONE related past incident.

### C. Machine Learning: SLA Prediction
- **Model:** Pre-trained Random Forest (or similar) saved as `sla_prediction_model.pkl` using `joblib`.
- **Purpose:** Estimates the probability that a specific incident will breach its Service Level Agreement (SLA).
- **Execution:** FastAPI endpoint `/api/predict-sla` receives incident features, runs them through the `.pkl` model, and returns a breach probability percentage and Risk Level (Low/Medium/High).

### D. Frontend (Next.js Application)
- **Tech Stack:** Next.js 14, React 18, TypeScript, Tailwind CSS, Recharts.
- **Role-Based Dashboards (`src/components/`):**
    - `executive-dashboard.tsx`: High-level metrics for leadership.
    - `operations-dashboard.tsx`: Real-time queue and alerts.
    - `data-quality-dashboard.tsx`: Tracks ingestion latency, field completeness, and duplicate suppression rates.
    - `sla-dashboard.tsx`: Visualizes data from the SLA Prediction ML model.
- **Chat Interface:** Implements the UI for communicating with the FastAPI backend (`/api/chat` -> `rag_pipeline.py`).
- **Ticket Board:** A Kanban-style board for tracking normalized incidents (`tickets-board.tsx`).

---

## 4. Key Architectural Decisions & Strengths
1. **Separation of Concerns:** Hard decoupling of raw ingestion (FastAPI webhooks) from data normalization (scheduled python scripts). This prevents a bad payload from taking down the ingestion API.
2. **DuckDB for Analytics:** Moving computationally heavy aggregations (e.g., Geo-distribution, hourly heatmaps) off PostgreSQL and onto DuckDB prevents analytical queries from slowing down transactional insertion.
3. **Strict RAG Fences:** Limiting Pinecone retrieval to `k=1` ensures the Chatbot provides deterministic, focused advice rather than a mashup of vaguely related incidents.
4. **Resiliency:** The simulator is built to generate messy real-world data (duplicates, missing fields), and the data pipeline is built to clean it (fingerprinting, duplicate suppression).
