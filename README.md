# Crucible: Semantic Search for Live Robotics Telemetry

Crucible is a proof-of-concept platform designed to ingest, analyze, and query live ROS 2 data using natural language. It demonstrates an end-to-end pipeline that transforms raw `.mcap` binary streams into vector-searchable mission contexts.

The objective of this repository is to validate the feasibility of using Large Language Models (LLMs) to correlate unstructured logs with structured time-series anomalies, served via a modern, responsive dashboard.

## Architecture

The system is designed as a full-stack monorepo separating concerns between high-performance data processing and reactive user interface, unified by a cloud-native database.

```
[Simulated Robot]
       │
       ▼
[Synthetic MCAP Generator] ─── (.mcap) ───┐
                                          │
                                          ▼
                                [Analysis Engine (Python)]
                                • FastAPI / Pydantic
                                • Foxglove MCAP Parsing
                                • Embeddings -> Supabase (vecs)
                                          │
                                          ▼
                                [Supabase (PostgreSQL)]
                                • Table: missions (Metadata)
                                • Table: telemetry_chunks (pgvector)
                                          ▲
                                          │
                                [Dashboard (Next.js)]
                                • TypeScript / React
                                • SWR (Real-time fetching)
                                • Recharts (Telemetry Viz)
```

## Repository Structure

- **`generators/`** : Standalone utilities to generate synthetic ROS 2 data. Simulates a mobile robot patrol with deterministic anomalies (e.g., thermal spikes, navigation failures).
- **`backend/`** : A FastAPI service that handles MCAP ingestion. It extracts topics, normalizes time-series data into semantic windows, and pushes vectors to PostgreSQL using the `vecs` library.
- **`frontend/`** : A Next.js 14 application providing the mission control interface. It fetches mission metadata directly from Supabase and visualizes the linked telemetry data.

## Technical Implementation

### 1. Data Generation (Python)

Crucible generates data programmatically to ensure reproducible edge cases. The generator outputs standard ROS 2 messages (`geometry_msgs`, `sensor_msgs`, `rcl_interfaces/Log`) serialized into the Foxglove MCAP standard.

### 2. The Analysis Layer (FastAPI + Supabase)

The Python backend acts as an ETL pipeline:

- **Ingest:** Deserializes MCAP chunks.
- **Semanticize:** Converts float streams into natural language (e.g., `value=11.2` -> "Voltage critical").
- **Vectorize:** Generates embeddings and upserts them into `pgvector` indices alongside relational foreign keys (`mission_id`).

### 3. The Interface (Next.js)

The frontend demonstrates a "human-in-the-loop" workflow. It uses:

- **Supabase JS Client** for direct, type-safe data fetching.
- **Server Components** for SEO and initial hydration.
- **Tailwind CSS** for a dark-mode, mission-control aesthetic.

## Getting Started

### Prerequisites

- Python 3.10+
- Node.js 18+
- Supabase Account (Free Tier)

### Installation

Clone the repository:

```
git clone [https://github.com/your-username/crucible.git](https://github.com/your-username/crucible.git)
cd crucible
```

**1. Environment Setup**
Create a `.env` file with your Supabase credentials:

```
SUPABASE_URL=your_url
SUPABASE_KEY=your_anon_key
DB_CONNECTION_STRING=postgresql://...
```

**2. Backend Setup**

```
cd backend
pip install -r requirements.txt
python main.py
```

**3. Frontend Setup**

```
cd frontend
npm install
npm run dev
```

## Design Limitations

- **Ingestion Latency:** The current implementation processes files synchronously. Production environments would utilize a message queue (Celery/RabbitMQ).
- **Embeddings:** Currently uses OpenAI/Cohere APIs. Latency could be improved by hosting local embedding models (e.g., SentenceTransformers) on GPU instances.
