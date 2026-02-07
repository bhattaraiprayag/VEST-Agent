# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

- Enhanced Vector Search with MiniLM + Weaviate (Planned Phase 3)
- LLM-as-Judge Evaluation (Planned Phase 4)

## [0.2.1] - 2026-02-07

### Fixed
- **Documentation**: Refined existing documentation to improve readability + navigability.

## [0.2.0] - 2025-11-13

### Added
- **Tool-Calling Framework (Phase 2)**: Introduced `agent_reasoning_node` allowing the LLM to selectively call tools.
- **New Tools**:
    - `intent_classifier_tool`: Wraps the regex/LLM classifier.
    - `template_retrieval_tool`: Fetches pre-written responses.
    - `knowledge_search_tool`: RAG pipeline wrapper.
- **Agentic Graph**: Replaced linear pipeline with a loop-enabled LangGraph (`create_agentic_triage_graph`).
- **Endpoint**: Added `/chat/agent/v2` for tool-calling capabilities.
- **Tests**: Comprehensive suite for tool logic and reasoning nodes.

### Changed
- **Latency**: Parallelized tool execution logic where possible.
- **Cost**: Optimized token usage by checking templates before RAG.

## [0.1.0] - 2025-11-08

### Added
- **LangGraph Foundation (Phase 1)**: Migrated from explicit Python state machine to LangGraph.
- **Core Nodes**: Only 10 deterministic nodes (PII Redaction, Safety Checks, Classification, etc).
- **Endpoint**: `/chat/agent` endpoint with full parity to legacy `/chat`.
- **Safety Guarantees**:
    - **Zero PII Exposure**: Deterministic redaction before LLM.
    - **Forbidden Intents**: Hard-coded escalation rules.
    - **Output Validation**: Pre-response checks for safety.
- **Tests**: 100% pass rate on 34 critical safety test cases.

### Fixed
- Addressed legacy "black box" behavior by making decision flow visualizable.

## [0.0.1] - 2025-11-05

- Initial release of legacy `/chat` endpoint.
- Basic RAG implementation with ChromaDB.
- Simple regex-based PII redaction.
