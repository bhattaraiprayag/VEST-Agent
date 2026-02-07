# Architecture & Design Decisions

This document details the architectural principles, system design, and decision-making process for the VEST (Verified Escalation & Support Triage) Agent.

## System Overview

The VEST Agent is a privacy-first, safety-critical customer support triage system designed to handle sensitive inquiries with deterministic safety guarantees. Unlike typical "always-on" generative agents, VEST prioritizes safety constraints over automation rates, ensuring Zero PII Exposure to LLMs and strict adherence to business policies.

### Core Philosophy
1.  **Safety > Automation Rate**: Bias toward escalation when in doubt.
2.  **Transparency > Black Box**: Explicit logic with no hidden agent loops.
3.  **Privacy > Marginal Accuracy**: Deterministic PII redaction *before* any LLM inference.
4.  **Pragmatism**: Simple, single-container deployment over complex microservices.

## Architecture Diagram

```mermaid
graph TD
    %% Define classes for styling
    classDef blue fill:#dceefb,stroke:#005a9c,stroke-width:1px,color:#000000;
    classDef orange fill:#fce5cd,stroke:#e69138,stroke-width:1px,color:#000000;
    classDef red fill:#f4cccc,stroke:#c90000,stroke-width:1px,color:#000000;
    classDef green fill:#d9ead3,stroke:#6aa84f,stroke-width:1px,color:#000000;
    classDef grey fill:#eeeeee,stroke:#999999,stroke-width:1px,color:#000000;

    %% Main Flow Nodes
    A(USER MESSAGE)
    B["[1] INPUT VALIDATION<br>(10-2000 chars)"]
    C["[2] PII DETECTION & REDACTION<br>(DETERMINISTIC)<br>Regex: email, phone, SSN, credit card, account IDs<br>Output: redacted_message + pii_metadata<br>Semantic markers: [EMAIL_ADDRESS], [PHONE_NUMBER], etc."]
    D{"[3] HIGH-RISK<br>PII CHECK"}
    E[AUTO-ESCALATE]
    F["[4] INTENT CLASSIFICATION<br>(on redacted message)<br>LLM classifies intent with PII context awareness<br>Confidence adjustment: reduce by 20% if PII removed critical context"]
    G["[5] RISK SCORING<br>Factors: intent type, confidence, PII presence<br>Output: risk_score (0.0-1.0)"]
    H{"[6] HARD RULE<br>CHECK"}
    I[ESCALATE]

    %% Decision Router Subgraph
    subgraph J_BLOCK ["[7] DECISION ROUTER (EXPLICIT PRECEDENCE)"]
        direction TB
        J1["1. Safety checks"]
        J2["2. Template matching (preferred)"]
        J3["3. RAG retrieval + generation (flexible)"]
    end
    
    K["4. Default: ESCALATE"]
    L["[8] RESPONSE GENERATION (if TEMPLATE or GENERATED)<br>TEMPLATE:<br>Use pre-written response<br>GENERATED:<br>Retrieve from vector DB →<br>LLM generates with context"]
    M["[9] OUTPUT VALIDATION<br>No PII leakage, no policy violations, length check"]
    N(RESPONSE TO USER)
    
    %% Logging Node
    O["[10] LOGGING (ALL LOGS PII-FREE BY DESIGN)"]

    %% Main Flow Edges
    A --> B
    B --> C
    C --> D
    D -- "YES (SSN, Credit Card)" --> E
    D -- "NO" --> F
    F --> G
    G --> H
    H -- "YES (FORBIDDEN_INTENTS)" --> I
    H -- "NO" --> J_BLOCK
    
    %% Edges from Decision Router
    J_BLOCK -- "4. Default: ESCALATE" --> K
    J1 --> L
    J2 --> L
    J3 --> L
    
    %% Post-processing Edges
    L --> M
    M --> N
    
    %% Logging Edges (dotted)
    B -.-> O
    C -.-> O
    E -.-> O
    F -.-> O
    I -.-> O
    K -.-> O
    L -.-> O
    M -.-> O
    
    %% Feedback Loop
    G -.-> C

    %% Apply Styles
    class B,C,F,G,L,M blue;
    class D,H orange;
    class E,I,K red;
    class N green;
    class O grey;
    class J1,J2,J3 green;

    %% Specific styles for rounded nodes and subgraph
    style A fill:#dceefb,stroke:#005a9c,stroke-width:1px,color:#000000,rx:10,ry:10;
    style N rx:10,ry:10;
    style J_BLOCK fill:#d9ead3,stroke:#6aa84f,stroke-width:1px,color:#000000;
```

## Key Architectural Decisions

### 1. Privacy-First: Deterministic PII Redaction Before LLM
**Decision**: Use regex-based PII detection that runs **BEFORE** any LLM API call.
**Rationale**: 
- **Guaranteed Redaction**: Regex logic is deterministic and testable, unlike probabilistic LLM behavior.
- **Cost Efficiency**: Reduces tokens sent to LLM.
- **Legal Compliance**: Ensures raw PII never leaves the controlled environment.
**Tradeoff**: Slight reduction (~10%) in intent classification accuracy due to context loss (e.g., specific account formats being redacted). Limit accepted for privacy.

### 2. Explicit State Machine Over Implicit Chains
**Decision**: Implement decision routing as explicit logic with clear precedence rules (initially LangChain chains, evolved to LangGraph).
**Rationale**:
- **Auditability**: Every decision path is predictable and logged.
- **Safety**: Hard-coded "Forbidden Intents" cannot be bypassed by prompt injection.
- **Debuggability**: Stack traces map directly to decision nodes.

### 3. Template-First Response Strategy
**Decision**: Prefer pre-written, human-vetted templates over generated responses.
**Rationale**:
- **Consistency**: Critical queries (e.g., billing) receive standardized legal-approved answers.
- **Latency**: Templates bypass the generation step (~500ms vs ~3s).
- **Hallucination Risk**: Zero risk for template responses.

### 4. ChromaDB Embedded Mode
**Decision**: Use ChromaDB in persistent embedded mode within the same container.
**Rationale**:
- **Simplicity**: No external vector database service required.
- **Sufficiency**: Knowledge base size (<1000 docs) fits comfortably in memory/disk.
- **Deployment**: Single container deployment is simplified.

### 5. Confidence Adjustment for PII Redaction
**Decision**: Dynamically reduce classification confidence by ~20% when heavy PII redaction occurs.
**Rationale**:
- **Safety Bias**: If the LLM is seeing a redacted message like "My [ACCOUNT_ID] is broken", it has less context. Lowering confidence forces escalation in ambiguous cases.

### 6. Risk Scoring Formula
**Decision**: Use an additive risk model: `Risk = Base_Risk(Intent) + PII_Penalty + Confidence_Penalty`.
**Rationale**:
- **Interpretability**: Each factor's contribution to the decision to escalate is transparent.
- **Tunability**: Weights can be adjusted based on production feedback without retraining models.

### 7. Output Validation as Safety Net
**Decision**: Validate all generated responses before returning to user.
**Rationale**:
- **Defense in Depth**: Even if the input was safe, the LLM might hallucinate or leak PII from the context.
- **Policy Check**: Ensures generated text adheres to length and content policies.

### 8. Stateless Architecture
**Decision**: No multi-turn session state; each request is independent.
**Rationale**:
- **Simplicity**: Eliminates complexity of session management and distributed state.
- **Privacy**: No risk of cross-request context leakage.
- **Fit**: Triage tasks are typically single-turn ("Where is my refund?", "How do I reset password?").

### 9. Structured JSON Logging
**Decision**: Use `structlog` for JSON-formatted logs with strict PII filtering.
**Rationale**:
- **Observability**: Logs are machine-readable and ingestible by ELK/Datadog.
- **Privacy**: Raw user messages are never logged; only metadata and redacted content (optional).

### 10. Single Container Deployment
**Decision**: Deploy as a single Docker container.
**Rationale**:
- **Portability**: Runs identically on local, Render, Fly.io, or AWS Fargate.
- **Simplicity**: Avoids Kubernetes overhead for a triage agent.
