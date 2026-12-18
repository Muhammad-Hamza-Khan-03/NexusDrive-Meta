# NexusDrive: end-to-end delivery ETA prediction system (overview)

NexusDrive predicts how long a last-mile delivery will take and whether it will be late. This repository is the overview: it explains how the three code repositories fit together. The system has an Apache Airflow ETL pipeline that builds the training data, a FastAPI service that serves two LightGBM models with Redis caching and MLflow tracking, and a React dashboard that calls the API. It is a working prototype built by one developer.

**Topics:** machine learning system design · MLOps · data engineering · Apache Airflow · MinIO · FastAPI · LightGBM · MLflow · Redis · React · TypeScript · Docker · logistics

## Repositories

| Part | What it does | Repository |
|---|---|---|
| Data pipeline | Airflow DAG: downloads delivery and weather CSVs from MinIO, enriches them per city, writes one training CSV | [NexusDrive-ETL-pipeline-Airflow](https://github.com/Muhammad-Hamza-Khan-03/NexusDrive-ETL-pipeline-Airflow) |
| Models and API | Trains XGBoost and LightGBM, keeps LightGBM, serves `POST /predict` with FastAPI, Redis and MLflow | [NexusDrive](https://github.com/Muhammad-Hamza-Khan-03/NexusDrive) |
| Dashboard | React, TypeScript and Vite page: pick a route, see the ETA and a delay flag | [NexusDrive-Web-frontend](https://github.com/Muhammad-Hamza-Khan-03/NexusDrive-Web-frontend) |

## Architecture

```mermaid
flowchart LR
  subgraph ETL["NexusDrive-ETL-pipeline-Airflow"]
    minio[("MinIO<br/>raw CSVs")] --> dag["Airflow DAG<br/>enrich per city"] --> out[("MinIO<br/>combined CSV")]
  end
  subgraph ML["NexusDrive"]
    train["train_model.py<br/>XGBoost vs LightGBM"] --> models[("models/*.pkl")]
    train --> mlflow[("MLflow")]
    models --> api["FastAPI<br/>POST /predict"]
    api <--> redis[("Redis cache")]
  end
  subgraph FE["NexusDrive-Web-frontend"]
    ui["React dashboard"]
  end
  out -. "offline, manual step" .-> train
  meteo[("Open-Meteo<br/>live weather")] --> ui
  ui -->|JSON request| api
  api -->|ETA + delay flag| ui
```

The dotted line matters: the pipeline output is not automatically fed into training. The two are separate steps, run by hand.

## How a prediction flows

1. The dashboard user picks a start and destination in Lahore, a traffic level and an area type.
2. The browser fetches live weather for the destination from Open-Meteo and turns it into the same weather label the model was trained with.
3. The dashboard sends one JSON request to `POST /predict`.
4. The API validates it with Pydantic, checks Redis, and on a miss runs both LightGBM pipelines.
5. The dashboard shows the ETA and "On track" or "Delay likely".

## Tech stack

| Layer | Tools |
|---|---|
| Data pipeline | Apache Airflow 3 (CeleryExecutor), MinIO (S3 API), pandas, PostgreSQL and Redis for Airflow itself |
| Machine learning | LightGBM, XGBoost, scikit-learn pipelines, MLflow |
| API | Python 3.11, FastAPI, Pydantic, Redis |
| Frontend | React 19, TypeScript, Vite, Tailwind CSS |
| Delivery | Docker, Docker Compose, GitHub Actions |

## Recorded model results

Training run of 8 September 2025: ETA regression MAE 0.94, RMSE 1.31, R² 0.45; delay classification accuracy 79.7%, ROC AUC 0.91. Error units, split and baseline were not recorded. Details in the [model API README](https://github.com/Muhammad-Hamza-Khan-03/NexusDrive#recorded-results).

## Run the whole system

```bash
git clone https://github.com/Muhammad-Hamza-Khan-03/NexusDrive
git clone https://github.com/Muhammad-Hamza-Khan-03/NexusDrive-Web-frontend

cd NexusDrive && docker-compose up --build          # API on :8000
cd ../NexusDrive-Web-frontend && npm install && npm run dev   # dashboard on :3000
```

The API ships with trained model files, so the pipeline is only needed to rebuild the training data. Its setup is in the [ETL README](https://github.com/Muhammad-Hamza-Khan-03/NexusDrive-ETL-pipeline-Airflow#run-it-locally).

## Limits

- Trained on Chinese and Amazon delivery data; the Lahore routes are illustrative.
- Useful only for short urban routes (about 25 km or less).
- Prototype only: no authentication, rate limiting or monitoring, and no production deployment.

## Author

Muhammad Hamza Khan, Full-Stack AI Engineer, Lahore, Pakistan · [Portfolio](https://muhammadhamzakhan.vercel.app/) · [LinkedIn](https://www.linkedin.com/in/muhammadhamzakhan/) · [GitHub](https://github.com/Muhammad-Hamza-Khan-03)
