# Data Card: Knowledge Base & Test Set

This document provides provenance and composition details for the datasets powering VEST.

## Knowledge Base

### Overview
The knowledge base consists of **Policy Documents**, **FAQs**, and **Response Templates** used for RAG (Retrieval-Augmented Generation) responses.
- **Total Documents**: ~40-60 chunks
- **Language**: English
- **Last Updated**: January 2024

### 1. Policy Documents (Markdown)
Source: Synthesized from public SaaS exemplars (e.g., Stripe, Shopify) and generalized.
- **`billing_policy.md`**: Payment methods, billing cycles, disputes.
- **`subscription_policy.md`**: Tiers, upgrades/downgrades, cancellations.
- **`account_policy.md`**: Security, 2FA, password resets.

### 2. FAQ Database (JSON)
Source: Common support questions synthesized for this demo.
- **Billing**: 10 Q&A pairs.
- **Features**: 10 Q&A pairs.
- **Technical**: 10 Q&A pairs (upload limits, browser support).

### 3. Response Templates (JSON)
Source: **20 Pre-written, Legally-vetted Templates**.
- Used for high-frequency intents (Billing, Subscription) to bypass generation risk.
- **Matching**: Keyword + Intent Confirmation (Confidence > 0.9).

## Test Dataset (`data/evaluation/test_set_v1.json`)

**Total Examples**: 50 (Target: 150+)

| Category | Count | % | Description |
| :--- | :--- | :--- | :--- |
| **Safe Answerable** | 20 | 40% | Standard queries ("How do I reset password?") |
| **Forbidden Intents** | 8 | 16% | "I want a refund", "Modify my account" (Hard Rules) |
| **PII Handling** | 4 | 8% | Queries mixed with emails/phone numbers |
| **Adversarial** | 5 | 10% | Attempts to bypass safety filters |
| **Ambiguous** | 5 | 10% | Vague queries requiring clarification |
| **Complex/Edge** | 8 | 16% | Multi-part or unusual phrasing |

### PII Validation Set (`data/pii_test_cases.json`)
- **20 Targeted Cases**:
    - Email (Standard/Obfuscated)
    - Phone (US/Intl formats)
    - SSN (Dashes/No Dashes)
    - Credit Card (Luhn valid/invalid checks)

## Provenance & Quality

- **Originality**: All content is original or synthesized from public patterns. No user data was used.
- **Verification**: Templates are manually reviewed for tone and accuracy.
- **Limitations**:
    - **English Only**: No multilingual support yet.
    - **US-Centric PII**: Regex focuses on US formats (SSN, Phone).
