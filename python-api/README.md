# Python Estimator API

FastAPI service that validates housing input, forwards prediction requests to the ML API, and keeps in-memory estimate history for the current process.

## Structure

```text
python-api/
  app/
    main.py
    schemas.py
    service.py
  tests/
  Dockerfile
  requirements.txt
```

## Run Locally

```bash
python -m pip install -r requirements.txt
python -m uvicorn app.main:app --host 0.0.0.0 --port 8001
```

Set `ML_API_URL` when the ML API is not running at `http://localhost:8000/predict`.

