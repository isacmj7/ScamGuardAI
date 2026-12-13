# ScamGuard

AI-powered scam and phishing message detection using **Google Gemini**, **ReAct prompting**, and a **Streamlit** web interface.

## Overview

ScamGuard analyzes text-based communications (SMS, emails, chat messages) to classify whether a message is `Scam`, `Not Scam`, or `Uncertain`, while providing step-by-step reasoning, inferred intent, and identified risk factors.

### Key Features

- **3-Step Detection Pipeline** (`pipeline/scam_detector/`):
  - **Builder** (`builder.py`): Formats messages using the ReAct prompt template (`llm/prompts/react.md`).
  - **Executor** (`executor.py`): Calls the Google Gemini API via `LLMClient` (`llm/client.py`) with exponential-backoff retries.
  - **Parser** (`parser.py`): Extracts structured JSON output (`label`, `reasoning`, `intent`, `risk_factors`) with a safe fallback when JSON is absent.
- **Interactive CLI** (`main.py`): Analyze individual messages from the terminal.
- **Batch Evaluation** (`evaluate.py`): Evaluate labeled CSV datasets in configurable batches and compute overall accuracy plus per-class recall and F1-score.
- **Streamlit Web App** (`streamlit/app.py`): Two-tab UI for single-message analysis and CSV dataset evaluation.

---

## Project Structure

```text
ScamGuard/
├── .github/
│   ├── ISSUE_TEMPLATE/
│   │   ├── bug_report.md
│   │   └── feature_request.md
│   ├── workflows/
│   │   └── ci.yml
│   └── PULL_REQUEST_TEMPLATE.md
├── llm/
│   ├── prompts/
│   │   └── react.md          # ReAct system prompt template
│   ├── __init__.py
│   ├── client.py             # Gemini API client with retry logic
│   └── prompts.py            # Prompt template loader and formatter
├── pipeline/
│   ├── scam_detector/
│   │   ├── __init__.py
│   │   ├── builder.py        # Strategy-based prompt builder
│   │   ├── detector.py       # ScamDetector orchestrator (single & batch)
│   │   ├── executor.py       # LLM execution wrapper
│   │   └── parser.py         # JSON output extractor and fallback handler
│   └── __init__.py
├── streamlit/
│   └── app.py                # Streamlit web dashboard
├── logs/                     # Runtime log directory
├── outputs/                  # Runtime output directory
├── config.py                 # Environment & dataset configuration
├── evaluate.py               # Dataset evaluation CLI & metrics calculation
├── main.py                   # Interactive single-message CLI
├── utils.py                  # Logging, JSON extraction, and file utilities
├── dataset.csv               # Labeled scam/not-scam dataset (1,000 rows)
├── test_scam_dataset.csv     # Small sample dataset for quick evaluation checks
├── requirements.txt          # Pinned Python dependencies
├── .env.example              # Environment variable template
├── .gitattributes
├── .gitignore
├── CONTRIBUTING.md
├── LICENSE
├── SECURITY.md
└── README.md
```

---

## Prerequisites

- **Python** 3.10+ (tested with Python 3.12)
- A **Google Gemini API key**

---

## Installation & Setup

1. **Clone the repository**

   ```bash
   git clone https://github.com/<your-username>/ScamGuard.git
   cd ScamGuard
   ```

2. **Create and activate a virtual environment**

   ```bash
   python3 -m venv .venv
   source .venv/bin/activate        # macOS / Linux
   # .venv\Scripts\activate         # Windows
   ```

3. **Install dependencies**

   ```bash
   pip install -r requirements.txt
   ```

4. **Configure environment variables**

   Copy `.env.example` to `.env` and add your Gemini API key:

   ```bash
   cp .env.example .env
   ```

   Edit `.env`:

   ```dotenv
   GEMINI_API_KEY=your_gemini_api_key_here
   DEFAULT_MODEL=gemini-3.5-flash-lite
   ```

   > **Note:** Never commit `.env` to version control. It is excluded by `.gitignore`.

---

## Usage

### 1. Streamlit Web App

Launch the web interface from the `ScamGuard/` directory:

```bash
streamlit run streamlit/app.py
```

- **Single Message** tab: Paste any message and click **Analyze Message** to view the predicted label, detected intent, risk factors, and AI reasoning.
- **Dataset Evaluation** tab: Upload a CSV file containing a text column (`text` or `message_text`) and a `label` column, set a message limit, and view overall accuracy, correct predictions, and per-class metrics.

### 2. Interactive CLI

Run single-message detection from the terminal:

```bash
python main.py
```

### 3. Dataset Evaluation CLI

Evaluate the detector on a labeled CSV dataset:

```bash
python evaluate.py test_scam_dataset.csv --verbose --batch-size 5
```

Available flags:

| Argument | Description | Default |
|---|---|---|
| `dataset` | Path to the labeled CSV dataset | *(required)* |
| `--limit` | Limit evaluation to the first `N` messages | `None` |
| `--verbose` | Print per-message true vs. predicted labels | `False` |
| `--batch-size` | Number of messages per batch | `10` |

Example with `dataset.csv` limited to 20 messages:

```bash
python evaluate.py dataset.csv --limit 20 --batch-size 10 --verbose
```

---

## Configuration & Dataset Format

Settings in `config.py`:

- `GEMINI_API_KEY`: Loaded from `.env` or environment variables.
- `DEFAULT_MODEL`: Defaults to `gemini-3.5-flash-lite` (override via `DEFAULT_MODEL` in `.env`).
- `MAX_RETRIES`: `3` (exponential backoff starting at `RETRY_DELAY = 2` seconds).
- `TEXT_COLUMNS`: `["text", "message_text", "message"]`
- `LABEL_COLUMN`: `"label"`

### Included Datasets

- `dataset.csv`: 1,000 labeled rows (`500` `Not Scam`, `500` `Scam`) with columns `message_text`, `label`, `intent_type`, and `flag_reason`.
- `test_scam_dataset.csv`: Small sample CSV with `text` and `label` columns.

---

## Contributing

Contributions are welcome! Please read [CONTRIBUTING.md](CONTRIBUTING.md) before opening a pull request.

## Security

Please review [SECURITY.md](SECURITY.md) for guidelines on handling API keys and reporting security issues.

## License

This project is licensed under the MIT License — see [LICENSE](LICENSE) for details.
# ScamGuardAI
