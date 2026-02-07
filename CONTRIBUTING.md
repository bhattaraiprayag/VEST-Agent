# Contributing to VEST Agent

Thank you for your interest in contributing to VEST! We welcome improvements that enhance safety, privacy, and efficiency.

## Development Process

1.  **Fork** the repository.
2.  **Create a Branch**: `git checkout -b feature/MyFeature`
3.  **Install Dependencies**: `uv sync`
4.  **Run Tests**: Ensure all tests pass (`uv run pytest`).
5.  **Commit**: Sign your commits if possible.
6.  **Push**: `git push origin feature/MyFeature`
7.  **Open a Pull Request**.

## Code Standards

- **Style**: Adhere to PEP8. Use `ruff` or `flake8` for linting.
- **Types**: Use strict type hints (`mypy` compliant).
- **Safety**: **NEVER** weaken PII redaction rules or remove hard-coded safety checks.

## Key Areas for Contribution

- **New Templates**: Add legally-vetted responses for common queries.
- **Internationalization**: Support non-US PII formats (e.g., UK Phone, IBAN).
- **Evaluation**: Add challenging test cases to `data/test_set_v1.json`.

## Reporting Issues

If you find a security vulnerability or PII leakage, please email [security@example.com] immediately. Do **NOT** open a public issue.
