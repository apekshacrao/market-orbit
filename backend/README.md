# Backend - AI Marketing Performance Analyzer

FastAPI backend providing REST APIs for authentication, dataset upload, analysis dispatch, and result retrieval.

## Setup & Run

From PowerShell at the repository root:

```bash
python -m pip install -r backend\requirements.txt
$env:PYTHONPATH = "."
python -m uvicorn app.main:app --app-dir backend --reload --host 127.0.0.1 --port 8000
```

If running from the `backend` directory instead, add the repository root to
`PYTHONPATH` so the sibling `analytics` package can be imported:

```powershell
$env:PYTHONPATH = ".."
python -m uvicorn app.main:app --reload --port 8000
```

The frontend is configured to call `http://localhost:8000/api/v1`. If the
backend is started on another port, set `VITE_API_BASE_URL` in
`frontend\.env` to match it before starting Vite.
