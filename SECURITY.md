# Security Policy

## Credential Hygiene

- Never commit `.env` files, API keys, tokens, or `.streamlit/secrets.toml` to the repository.
- Always configure `GEMINI_API_KEY` locally using `.env` (based on `.env.example`) or your deployment platform's secret manager.
- If an API key is accidentally committed, revoke and rotate it immediately in Google AI Studio / Google Cloud Console and rewrite git history before pushing.

## Reporting a Vulnerability

If you discover a security vulnerability in ScamGuard, please do not open a public GitHub issue with exploit details. Instead, report it privately to the repository maintainer so it can be investigated and resolved promptly.
