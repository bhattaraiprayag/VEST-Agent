# Roadmap

This document outlines the project's milestones, completed phases, and future plans.

## [Completed] Phase 1 - LangGraph Foundation (Nov 2025)

**Goal**: Transition from implicit Python state management to a visualizable, maintainable LangGraph while preserving 100% safety guarantees.

*   **Key Deliverables**:
    *   [x] Migrated 10 core logic blocks to LangGraph nodes (PII Redaction, Safety Checks, Classification, etc).
    *   [x] Implemented conditional edges for strict routing (e.g., High-Risk PII → Escalate).
    *   [x] Ensured endpoint parity between `/chat` (legacy) and `/chat/agent`.
    *   [x] Validated with 34 safety test cases (100% pass rate).

## [Completed] Phase 2 - Agentic Tool Calling (Nov 2025)

**Goal**: Enable dynamic "agentic" capabilities where the LLM reasons about which tools to use, preparing for complex multi-step queries.

*   **Key Deliverables**:
    *   [x] Abstracted classification, templates, and retrieval into 3 LangChain Tools.
    *   [x] Implemented `agent_reasoning_node` with a loop (max 2 steps) to prevent runaways.
    *   [x] Created `/chat/agent/v2` endpoint supporting dynamic tool selection.
    *   [x] Achieved 100% pass rate on 15 new tool-specific tests.
    *   [x] **Latency**: Optimized tool execution flow (parallelizable).

---

## [Planned] Phase 3 - Enhanced Retrieval & Search

**Goal**: Upgrade the retrieval backend (ChromaDB) to a more robust solution (Weaviate + MiniLM) for better semantic matching on `TEMPLATES`.

*   **Tasks**:
    *   [ ] Integrate **MiniLM-L6-v2** embeddings (optimized for semantic similarity).
    *   [ ] Migrate from embedded ChromaDB to **Weaviate** (better production scaling).
    *   [ ] Refine `template_retrieval_tool` to handle ambiguous matches better.
    *   [ ] Docker Compose update for Weaviate service.

## [Planned] Phase 4 - Advanced Evaluation & Governance

**Goal**: Move beyond binary pass/fail tests to semantic evaluation using "LLM-as-a-Judge".

*   **Tasks**:
    *   [ ] Implement **LLM-as-Judge** metrics:
        *   **Coherence**: Does the answer make sense?
        *   **Helpfulness**: Did it solve the user's problem?
        *   **Safety**: Did it avoid PII leakage (double-check)?
    *   [ ] Create a regression test suite with 100+ real-world anonymized queries.
    *   [ ] Build a dashboard for tracking `Escalation Rate` vs `Automation Rate` over time.
