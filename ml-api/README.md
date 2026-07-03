# ML API

FastAPI service that serves the trained scikit-learn housing price model.

## Structure

```text
ml-api/
  app/
    main.py
    model_service.py
    schemas.py
  tests/
  model.pkl
  metrics.json
  train_model.py
  Dockerfile
  requirements.txt
```

## Run Locally

```bash
python -m pip install -r requirements.txt
python -m uvicorn app.main:app --host 0.0.0.0 --port 8000
```

Retrain the model from this folder with:

```bash
python train_model.py
```

