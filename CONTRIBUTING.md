# Contributing to Azure & Multicloud AI FinOps Studio

Thank you for considering contributing! This guide covers local development, testing, and pull request conventions.

## Local Setup

1. Clone the repository and create a Python 3.11+ virtual environment:
   ```bash
   git clone https://github.com/GabrielPVCau/azure-multicloud-ai-finops-studio.git
   cd azure-multicloud-ai-finops-studio
   python -m venv .venv
   # Windows PowerShell: .venv\Scripts\Activate.ps1
   # Linux/macOS: source .venv/bin/activate
   pip install -r requirements.txt
   ```
2. Start the FastAPI app locally:
   ```bash
   uvicorn app.main:app --reload --port 8001
   ```
3. Run the automated test suite (matching [`.github/workflows/ci.yml`](./.github/workflows/ci.yml)):
   ```bash
   python -m pytest -v
   ```

## Project Structure & Guidelines

- `app/catalog.py` — Cloud provider specs, LLM pricing catalog, and reference use cases.
- `app/calculator.py` — Deterministic FinOps, 12-month TCO, Payback, and ROI calculation engine.
- `app/proposal_gen.py` — Mermaid architecture and executive proposal generator.
- `app/main.py` — FastAPI routes and Pydantic request schemas.
- `tests/test_calculator_and_api.py` — API and FinOps logic tests.
- `docs/` — Architecture Decision Records (ADRs) documenting modeling assumptions.

When changing pricing assumptions or FinOps formulas:
- Keep calculations deterministic and documented in `docs/`.
- Add or update tests in `tests/test_calculator_and_api.py`.

## Pull Request Process

1. Create a descriptive branch from `main` (e.g., `feat/add-provider`, `fix/tco-rounding`, `docs/update-adr`).
2. Use clear commit prefixes (`feat:`, `fix:`, `docs:`, `ci:`, `test:`).
3. Ensure `python -m pytest -v` passes locally before opening a Pull Request.
4. Keep PRs focused and include a brief summary of what changed and why.
