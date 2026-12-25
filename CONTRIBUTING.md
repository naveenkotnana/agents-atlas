# Contributing to Atlas

1. Copy `.env.example` to `.env` and configure `DATABASE_URL` (SQLite fallback or PostgreSQL + `pgvector`) and `OLLAMA_BASE_URL`.
2. Install dependencies: `pip install -r requirements.txt` (keep `pyproject.toml` and `requirements.txt` in sync).
3. Run checks before opening a PR:
   - `ruff check app tests scripts`
   - `pytest -q`
