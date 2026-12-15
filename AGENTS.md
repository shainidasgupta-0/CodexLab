# Repository Guidelines

## Project Structure & Module Organization

This repository is a FastAPI task tracker and a hands-on Codex lab. `app/main.py` defines routes, `app/schemas.py` defines Pydantic models, `app/service.py` contains task logic, and `app/store.py` handles JSON persistence. Sample records live in `data/tasks.json`. The lab instructions and verification scenarios are in `README.md`. There is currently no dedicated test or assets directory.

## Build, Test, and Development Commands

Use Python 3.11 or later. From the repository root:

```bash
python -m venv .venv
python -m pip install -r requirements.txt
uvicorn app.main:app --reload
```

Activate the environment before installing and running: use `source .venv/bin/activate` on macOS/Linux or `.\.venv\Scripts\Activate.ps1` in PowerShell. The API runs at `http://127.0.0.1:8000`; interactive documentation is at `/docs`. There is no separate build step.

## Coding Style & Naming Conventions

Follow the existing Python style: four-space indentation, type annotations, `snake_case` functions and variables, and `PascalCase` Pydantic models and enums. Keep routes thin, task rules in the service, and file access in the store. No formatter or linter is configured; keep changes consistent with neighboring code.

## Testing Guidelines

No test framework or coverage target is currently configured. Verify changes using the API examples in the README and `/docs`; exercise both successful and error cases. For filtering changes, check status and search separately and together. For completion changes, retrieve the task after completing it to verify persistence. If adding automated tests, place them in `tests/` and name files `test_*.py`; document any new test dependencies and commands.

## Commit & Pull Request Guidelines

Recent commits use short, imperative subjects, sometimes with a prefix such as `docs:`. Use a concise subject that describes the change, for example `Fix task status filtering`. Before committing, review `data/tasks.json` and restore changes caused only by manual testing. Pull requests should describe the behavior changed, summarize verification, and link a relevant issue when available.
