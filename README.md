# CrewAIProjects — Sales Pipeline

Small project that implements a sales/lead scoring pipeline.

Key files
- `SalesPipeline.py` — main implementation. Contains `SalesPipeline` class and a `lead_scoring_crew` variable.

Requirements
- Python 3.8+
- Third-party packages listed in the project (check imports in `SalesPipeline.py`)

Quick setup
1. Create and activate a virtual environment:
   - macOS:
     ```
     python3 -m venv .venv
     source .venv/bin/activate
     ```
2. Install dependencies:
   ```
   pip install -r requirements.txt
   ```
   If `requirements.txt` is not present, inspect `SalesPipeline.py` and install required packages manually.

Environment
- The project may read secrets or configuration from environment variables (e.g., `OPENAI_MODEL_NAME`) or an `.env`. Do not commit sensitive keys to the repository.
- Recommended .gitignore entries:
  ```
  .env
  .venv/
  __pycache__/
  *.pyc
  ```

Run
- Typical usage (adjust to actual entrypoints in `SalesPipeline.py`):
  ```
  python SalesPipeline.py
  ```

Tests
- Add test files under `tests/` and run with your preferred test runner (pytest/unittest).

Git / GitHub
- Remove secrets before pushing.
- To stop tracking a local `.gitignore` file but keep it locally:
  ```
  git rm --cached .gitignore
  git commit -m "Stop tracking .gitignore"
  git push origin main
  ```

Notes
- Inspect `SalesPipeline.py` for configuration points and any external API usage before running.
- Add README improvements, examples, and usage snippets as the project evolves.
