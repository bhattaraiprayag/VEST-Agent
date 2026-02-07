# Quick Start Guide

This guide will help you get the VEST Agent running locally in minutes.

## Prerequisites

- **Python 3.11+** installed.
- **[uv](https://github.com/astral-sh/uv)** installed (recommended) or `pip`.
- **Docker** (optional, for containerized run).
- **OpenAI API Key**: Required for LLM features.

## 🚀 Setup with `uv` (Recommended)

1.  **Clone the Repository**:
    ```bash
    git clone https://github.com/yourusername/VEST-Agent.git
    cd VEST-Agent
    ```

2.  **Environment Setup**:
    ```bash
    cp .env.example .env
    # Edit .env and add your OPENAI_API_KEY
    ```

3.  **Install Dependencies**:
    ```bash
    uv sync
    ```

4.  **Ingest Knowledge Base**:
    Before running the agent, you need to populate the vector database with policy documents and FAQs.
    ```bash
    uv run python scripts/ingest_knowledge_base.py
    ```

5.  **Run the Server**:
    Start the FastAPI application with hot-reloading.
    ```bash
    uv run uvicorn src.api.main:app --reload
    ```

    The API will be available at `http://localhost:8000`.
    - Swagger UI: `http://localhost:8000/docs`
    - Health Check: `http://localhost:8000/health`

## 🐳 Setup with Docker

If you prefer to run everything in a container:

1.  **Build and Run**:
    ```bash
    docker-compose up --build -d
    ```

2.  **Ingest data (first time only)**:
    ```bash
    docker-compose exec vest-agent python scripts/ingest_knowledge_base.py
    ```

3.  **Access API**:
    Navigate to `http://localhost:8000/docs`.

## 🧪 Verify Installation

Send a test request to ensure the agent is working correctly.

```bash
curl -X POST http://localhost:8000/chat/agent \
  -H "Content-Type: application/json" \
  -d '{"message": "What are your business hours?"}'
```

You should receive a JSON response with an `action` (e.g., `TEMPLATE` or `GENERATED`) and a `response`.

## 🐛 Troubleshooting

- **Vector DB Not Found**: Ensure you ran `scripts/ingest_knowledge_base.py`.
- **API Key Missing**: Check your `.env` file and ensure `OPENAI_API_KEY` is set.
- **Port In Use**: If port 8000 is taken, modify the `uvicorn` command or `docker-compose.yml`.
