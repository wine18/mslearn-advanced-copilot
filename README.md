[![Open in GitHub Codespaces](https://github.com/codespaces/badge.svg)](https://codespaces.new/MicrosoftDocs/mslearn-advanced-copilot)

# Apply advanced GitHub Copilot techniques

This repository contains a Python web app that exposes a Travel Weather API and examples for using GitHub Copilot to add routes, tests, and documentation.

## Quick start (local, dev container or Codespaces)

Prerequisites
- Python 3.8+
- pip
- (Optional) Docker & Docker Compose
- This workspace runs in a Debian 11 dev container; common CLIs are available on PATH.
- Use "$BROWSER" <url> to open a URL in the host browser from the container.

Clone and create a virtual environment
```bash
git clone <REPO_URL>
cd <REPO_DIR>
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

Run the app (development)
```bash
# If the app is an ASGI app (FastAPI / Starlette / similar)
uvicorn main:app --reload --host 0.0.0.0 --port 8000
# Or use the project start script if provided:
# ./start.sh
```

Open the interactive API docs
```bash
# From the dev container / Codespace:
$BROWSER http://localhost:8000/docs
```

Example: call the new endpoint for country cities
```bash
curl -sS http://localhost:8000/countries/Spain | jq
# If the endpoint accepts a month query parameter:
curl -sS "http://localhost:8000/countries/Spain?month=6" | jq
```
Expected JSON: a list or object describing cities and their historical high/low for the given month.

Run tests
```bash
# From the repository root
pytest -q
```
- Add tests under tests/ (e.g., tests/test_countries.py). Ensure at least one pytest function covers the /countries/{country} GET route (example uses "Spain").

Docker (optional)
```bash
# Build
docker build -t travel-weather .
# Run
docker run --rm -p 8000:8000 travel-weather
# Or use docker-compose if a compose file is provided:
docker-compose up --build
```

Developer notes
- Route behavior: implement GET /countries/{country} to return only JSON and to list cities (optionally filtered by a month query parameter).
- Tests: prefer deterministic sample data in tests (use a test data file or monkeypatch the data loader).
- Use Copilot chat or inline suggestions to prototype route and test code, then refine and run pytest until green.

Troubleshooting
- Port conflicts: change --port or set environment variable (PORT).
- If the API does not show in /docs, confirm the app is running and that the route uses a supported path decorator (e.g., @app.get).
- From Codespaces: use the forwarded port preview or $BROWSER to open the docs URL.

License and legal
See LICENSE and LICENSE-CODE in the repository root for content and code license info.

For more detailed contributor or environment instructions, replace placeholders (e.g., <REPO_URL>, <ENV_VAR>) with project-specific values.
