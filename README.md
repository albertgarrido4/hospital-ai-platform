# Hospital AI Platform

An academic platform that supports two hospital tasks: classifying chest X-rays and estimating triage priority. It covers the full path from data to user, with a Spark pipeline, two machine learning models, a REST API and a web dashboard, all running in Docker.

> **Not for clinical use.** This is a student project. Its predictions have not been clinically validated and must not be used for diagnosis or to make decisions about patients.

## What it does

- **Chest X-ray classification:** upload an image and get a prediction (healthy, pneumonia or COVID-19) with the probability of each class. Low-confidence predictions and poor-quality images are flagged for review.
- **Triage support:** enter vital signs and symptoms to get a risk level, from low to critical, and a suggested priority.
- **Data quality pipeline:** a Spark job validates radiology records, separates incomplete, mislabeled or duplicated ones, and logs every run.
- **Dashboard:** shows predictions, study history, pipeline status and data quality events.

## Architecture

```mermaid
flowchart LR
    User([User]) --> Dashboard[Dashboard<br/>Flask]
    Dashboard --> API[REST API<br/>FastAPI]
    Dashboard --> MinIO[(MinIO<br/>images and reports)]
    Models[ML models<br/>PyTorch, scikit-learn] --> API
    API --> DB[(PostgreSQL)]
    API --> MinIO
    CSV[Radiology records<br/>CSV] --> Spark[Data pipeline<br/>Spark]
    Spark --> DB
    Spark --> MinIO
```

## Models

### Chest X-ray classifier

A ResNet18 trained from scratch for 5 epochs on [Chest X-ray (Covid-19 & Pneumonia)](https://www.kaggle.com/datasets/prashant268/chest-xray-covid19-pneumonia), a public Kaggle dataset of 6,432 images. Class weights compensate for the imbalance between classes. Results on the 1,288 test images:

| Class | Precision | Recall | F1 | Images |
|---|---|---|---|---|
| COVID-19 | 0.96 | 0.98 | 0.97 | 116 |
| Healthy | 0.86 | 0.91 | 0.88 | 317 |
| Pneumonia | 0.97 | 0.95 | 0.96 | 855 |

**Overall accuracy: 93.9%.** The most common error is confusing healthy and pneumonia images. Full metrics are in [`models/radiology_cnn_metrics.json`](models/radiology_cnn_metrics.json).

### Triage model

A random forest with calibrated probabilities, trained on 8,000 synthetic patients labeled with rules inspired by the NEWS2 early warning score. Because the data is synthetic, its metrics only show how well it learns those rules, not how it would perform with real patients.

The trained file is not in the repository. Until you train it, the API uses a rule-based fallback.

## Tech stack

- **Machine learning:** PyTorch, scikit-learn
- **Data:** Apache Spark, PostgreSQL, MinIO
- **Backend:** FastAPI
- **Dashboard:** Flask
- **Infrastructure:** Docker Compose, GitHub Actions

## Getting started

You need Docker with Docker Compose.

### 1. Configure

```bash
cp .env.example .env
```

Replace every `replace_with_*` value in `.env`. The file also includes two demo users for the dashboard, with their passwords in the comments. They are for local use only.

### 2. Start the platform

```bash
docker compose up -d --build
```

| Service | URL |
|---|---|
| Dashboard | http://localhost:8501 |
| API documentation | http://localhost:8000/docs |
| MinIO console | http://localhost:9001 |

The X-ray model is included, so you can classify images straight away.

### 3. Optional jobs

Train the triage model:

```bash
docker compose --profile triage-training up --build triage-trainer
```

Run the data pipeline on the sample records:

```bash
docker compose --profile pipeline up --build pipeline
```

Retrain the X-ray model. This needs an NVIDIA GPU and the Kaggle dataset, with its images in `data/Data/train` and `data/Data/test`, each with the folders `COVID19`, `NORMAL` and `PNEUMONIA`:

```bash
docker compose --profile training up --build model-trainer
```

## Tests

The backend and the dashboard have 164 automated tests, which run without a database or object storage. GitHub Actions is configured to run them on pushes and pull requests to `main`.

```bash
# From the project root, in a Python 3.11 virtual environment
(cd backend && pip install -r requirements-dev.txt && pytest)
(cd dashboard && pip install -r requirements-dev.txt && pytest)
```

## Project structure

```
backend/     REST API and model inference
dashboard/   Web interface
pipeline/    Spark data quality job
ml/          Model training
models/      Trained X-ray model and its metrics
data/        Sample records
docs/        Technical documentation (Spanish)
```

## Limitations

- The X-ray model was trained on a single public dataset, so it may not work as well with images from other hospitals or equipment.
- The triage model has never seen real patient data.
- The sample records used by the pipeline are simulated.
- The platform is designed to run locally and is not hardened for production.

## Team

Final integrated project of the Master's in Artificial Intelligence and Big Data at La Salle Gràcia, built by:

- [Albert Garrido](https://github.com/albertgarrido4)
- [Oriol Fontcuberta](https://github.com/oriolfontcu)
- Unai Canet

The interface and some of the documentation are in Spanish.
