# HSBC Coding Challenge

## Task Folders

- Task 1 - Housing Price Prediction Model API: `ml-api`
- Task 2 - Multi-Application Next.js Portal:
  - Frontend: `portal`
  - Python backend for Property Value Estimator: `python-api`
  - Java backend for Property Market Analysis: `java-api`
  - Shared dataset: `data`

## Run With Docker

From the repository root:

```bash
docker compose up --build
```

Open:

- Portal: http://localhost:3000
- Task 1 ML API Swagger: http://localhost:8000/docs
- Python API Swagger: http://localhost:8001/docs
- Java API Swagger: http://localhost:8080/swagger-ui.html

Stop all services:

```bash
docker compose down
```

## Run Locally

Start each service in a separate terminal.

### Task 1: ML API

```bash
cd ml-api
python -m pip install -r requirements.txt
python -m uvicorn app.main:app --host 0.0.0.0 --port 8000 
```

URL: http://localhost:8000/docs

### Task 2: Python Backend

```bash
cd python-api
python -m pip install -r requirements.txt
python -m uvicorn app.main:app --host 0.0.0.0 --port 8001
```

URL: http://localhost:8001/docs

### Task 2: Java Backend

```powershell
cd java-api
.\mvnw.cmd spring-boot:run
```

URL: http://localhost:8080/swagger-ui.html

### Task 2: Next.js Portal

```bash
cd portal
npm install
npm run dev
```

URL: http://localhost:3000
