# VEST Agent (Verified Escalation & Support Triage)

**VEST** is a privacy-first, safety-critical customer support triage agent designed for high-stakes environments. Unlike typical "wrapper" chatbots, VEST prioritizes **safety over automation**, guaranteeing zero PII exposure to LLMs and strict adherence to business policies through deterministic routing.

## 🚀 Key Features

- **Zero PII Exposure**: Deterministic regex-based redaction runs *before* any LLM call.
- **Explicit Safety Guarantees**: Hard-coded "Forbidden Intents" (e.g., refunds, account modifications) are never automated.
- **Hybrid Response Engine**: 
  - **Templates**: Instant, legally-vetted answers for common queries (0ms cost, 0 risk).
  - **RAG**: Retrieval-Augmented Generation for complex policy questions (grounded in knowledge base).
- **Audit-Ready**: Every decision path is logged with a reason code (e.g., `ESCALATE_HIGH_RISK_PII`, `TEMPLATE_MATCH`).
- **Production-Grade**: Dockerized, structured JSON logging, and comprehensive test suite.

## 🛠️ Tech Stack

- **Core**: Python 3.11+, FastAPI
- **Agent Framework**: LangGraph (State Machine), LangChain
- **LLM**: OpenAI GPT-4o-mini (Classification), GPT-4o (Generation)
- **Vector DB**: ChromaDB (Embedded)
- **Deployment**: Docker, Docker Compose
- **Tooling**: `uv` (Package Management), `pytest`

## 📂 Project Structure

```bash
.
├── src/
│   ├── agent/          # LangGraph state machine & tools
│   ├── api/            # FastAPI endpoints
│   ├── config.py       # Configuration & env vars
│   ├── pii_redactor.py # Deterministic PII logic
│   └── ...
├── data/               # Knowledge base & templates
├── tests/              # Comprehensive test suite
├── scripts/            # Utility scripts (ingestion, etc)
├── docs/               # Additional documentation
├── .env.example        # Environment template
├── Dockerfile          # Production image
├── pyproject.toml      # Dependencies (uv)
└── uv.lock             # Lockfile
```

## 🏁 Quick Start

See [QUICKSTART.md](./QUICKSTART.md) for detailed setup instructions.

## 📖 Documentation

- **[ARCHITECTURE.md](./ARCHITECTURE.md)**: System design, decision 
decisions, and diagrams.
- **[DATA_CARD.md](./DATA_CARD.md)**: Details on the knowledge base and test datasets.
- **[DEPLOYMENT.md](./DEPLOYMENT.md)**: Deployment guides (Local, Render, Fly.io).
- **[CHANGELOG.md](./CHANGELOG.md)**: Version history and updates.
- **[ROADMAP.md](./ROADMAP.md)**: Future plans and completed phases.

## 🧪 Testing

Run the test suite to verify safety guarantees:

```bash
# Run all tests
uv run pytest

# Run specific PII redaction tests
uv run pytest tests/test_pii_redaction.py -v
```

## 🤝 Contributing

See [CONTRIBUTING.md](./CONTRIBUTING.md) for guidelines.

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](./LICENSE) file for details.
