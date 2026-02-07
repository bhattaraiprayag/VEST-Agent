# Deployment Guide

Detailed instructions for deploying VEST to production environments.

## Prerequisites

- **Docker**: 20.10+
- **OpenAI API Key**: Required (`OPENAI_API_KEY`)
- **RAM**: 1GB+ (Vector DB is in-memory)
- **CPU**: 1 Core+

## 1. Local Development (Docker)

To run the full stack locally:

```bash
# 1. Clone & Setup Env
cp .env.example .env

# 2. Build Image
docker-compose build

# 3. Start Services
docker-compose up -d

# 4. Ingest Initial Data (First Run Only)
docker-compose exec vest-agent python scripts/ingest_knowledge_base.py
```

### Access Points
- **API**: `http://localhost:8000`
- **Docs**: `http://localhost:8000/docs`
- **Health**: `http://localhost:8000/health`

## 2. Cloud Deployment (Render)

Render is the recommended platform for simple deployments.

1.  **Create Service**:
    - Connect GitHub Repo
    - Type: **Web Service**
    - Runtime: **Docker**
    - Region: Closest to users

2.  **Environment Variables**:
    - `OPENAI_API_KEY`: *Your Key*
    - `LOG_LEVEL`: `INFO`
    - `ENVIRONMENT`: `production`

3.  **Persistent Disk (Recommended)**:
    - Mount Path: `/app/data/vector_db`
    - Size: 1GB

4.  **Ingest Data**:
    - SSH into the service via Render Shell
    - Run: `python scripts/ingest_knowledge_base.py`

## 3. Cloud Deployment (Fly.io)

1.  **Launch**:
    ```bash
    fly launch --no-deploy
    ```

2.  **Configure Volume**:
    ```bash
    fly volumes create vector_db_volume --size 1
    ```

3.  **Deploy**:
    ```bash
    fly deploy
    ```

## 4. Production Considerations

### Security
- **API Keys**: Use secret managers, never commit keys.
- **Rate Limiting**: Add middleware (e.g., specific to IP) if exposed publicly.
- **Input Validation**: `InputValidator` checks length (10-2000 chars).

### Monitoring
- **Logs**: JSON logs (filtered PII-free) can be piped to Datadog/ELK.
- **Health Checks**: `/health` endpoint exposes DB and LLM status.
- **Metrics**: `/metrics` endpoint exposes escalation rates.

### Backup & Recovery
- **Vector DB**: Backup `/app/data/vector_db` regularly if using persistent volume.
- **Policies**: Keep master copies in `data/knowledge_base/` in git.

## 5. Troubleshooting

**"Vector DB Not Found"**:
- Solution: Run `python scripts/ingest_knowledge_base.py` again.

**"High Escalation Rate"**:
- Check logs for reason codes. Common reasons:
    - `LOW_CONFIDENCE`: Adjust `MIN_CONFIDENCE_THRESHOLD` in config.
    - `PII_DETECTED`: Check if benign text is flagging as PII.
