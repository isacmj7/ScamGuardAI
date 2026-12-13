# Contributing to ScamGuard

Thank you for your interest in contributing to **ScamGuard**!

## Development Setup

1. Fork the repository and clone your fork locally.
2. Create a virtual environment and install dependencies:
   ```bash
   python3 -m venv .venv
   source .venv/bin/activate
   pip install -r requirements.txt
   ```
3. Copy `.env.example` to `.env` and set your local `GEMINI_API_KEY`.

## Workflow

1. Create a feature or fix branch from `main`:
   ```bash
   git checkout -b feat/your-feature-name
   ```
2. Make focused, well-documented changes.
3. Verify Python syntax and imports before committing:
   ```bash
   python -m compileall -q config.py evaluate.py main.py utils.py llm pipeline streamlit
   ```
4. Never stage or commit `.env`, API keys, `.venv/`, `__pycache__/`, or generated logs/outputs.
5. Open a Pull Request targeting `main` and fill out the PR template clearly.
