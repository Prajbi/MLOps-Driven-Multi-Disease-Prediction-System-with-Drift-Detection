# 🚀 MLOps-Driven Multi-Disease Prediction System with Drift Detection

## Overview

This project is a production-ready MLOps platform for predicting multiple diseases using Machine Learning while ensuring reliability through monitoring, model versioning, explainability, and drift detection.

The system provides REST APIs for disease prediction, tracks model performance, monitors incoming data for drift, and supports automated deployment using Docker and CI/CD pipelines.

---

## ✨ Features

### Healthcare Predictions

* Diabetes Prediction
* Chronic Kidney Disease (CKD) Prediction
* Chronic Liver Disease (CLD) Prediction
* Heart Disease Prediction

### MLOps Capabilities

* FastAPI-based REST API
* MLflow Experiment Tracking
* DVC Dataset Versioning
* Evidently AI Drift Detection
* SHAP Explainability
* Docker Containerization
* CI/CD Pipeline
* Model Version Management
* Prediction Logging & Monitoring
* Database-backed Audit Trail
* API Key Authentication
* Health Monitoring Endpoints

---

## 🏗️ Architecture

```text
User Request
      │
      ▼
 FastAPI API Layer
      │
      ▼
 Input Validation
      │
      ▼
 Disease Models
 ├── Diabetes
 ├── CKD
 ├── CLD
 └── Heart
      │
      ▼
 Prediction Engine
      │
      ├── Logging
      ├── MLflow Tracking
      ├── Database Storage
      └── Drift Monitoring
      │
      ▼
 Response API
```

---

## 🩺 Diseases Supported

### Diabetes

Input Features:

* HbA1c Level
* Blood Glucose Level
* Age

### Chronic Kidney Disease (CKD)

Input Features:

* Age
* Hemoglobin
* Packed Cell Volume
* Red Blood Cell Count
* Serum Creatinine

### Chronic Liver Disease (CLD)

Input Features:

* Alkaline Phosphatase
* SGOT
* SGPT
* Total Bilirubin
* Albumin
* Total Proteins

### Heart Disease

Input Features:

* Age
* Cholesterol
* Resting Blood Pressure
* Chest Pain Type
* Maximum Heart Rate

---

## 🔍 Explainable AI (XAI)

The system integrates SHAP (SHapley Additive Explanations) to provide model interpretability.

Features:

* Global Feature Importance
* SHAP Summary Plots
* Feature Contribution Analysis
* Model Transparency

Supported for:

* Diabetes
* CKD
* CLD
* Heart Disease

---

## 📊 Data Drift Detection

The platform continuously monitors incoming prediction data using Evidently AI.

Capabilities:

* Data Drift Detection
* Feature Distribution Monitoring
* Drift Reports
* Model Health Monitoring
* Retraining Trigger Support

---

## 🛠️ Technology Stack

### Backend

* FastAPI
* Uvicorn
* SQLAlchemy
* PostgreSQL

### Machine Learning

* Scikit-Learn
* SHAP
* Optuna
* Imbalanced-Learn

### MLOps

* MLflow
* DVC
* Evidently AI
* Great Expectations

### DevOps

* Docker
* Docker Compose
* GitHub Actions

### Data Processing

* NumPy
* Pandas
* Joblib

---

## 📁 Project Structure

```text
PROJECT/
│
├── api/
├── src/
├── models/
├── data/
├── tests/
├── reports/
│
├── .github/
│   └── workflows/
│
├── Dockerfile
├── docker-compose.yml
├── docker-compose.prod.yml
├── dvc.yml
├── config.py
├── database.py
├── logger.py
├── requirements.txt
└── README.md
```

---

## ⚙️ Installation

### Clone Repository

```bash
git clone https://github.com/abishek2005/MLOps-Driven-Multi-Disease-Prediction-System-with-Drift-Detection.git

cd MLOps-Driven-Multi-Disease-Prediction-System-with-Drift-Detection
```

### Create Virtual Environment

```bash
python -m venv .venv
```

### Activate Environment

Windows:

```bash
.venv\Scripts\activate
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

---

## ▶️ Run Application

```bash
python -m api.main
```

API Documentation:

```text
http://localhost:8000/docs
```

---

## 🐳 Docker Deployment

Build Image:

```bash
docker build -t mlops-disease-prediction .
```

Run Container:

```bash
docker run -p 8000:8000 mlops-disease-prediction
```

Using Docker Compose:

```bash
docker-compose up -d
```

---

## 📈 Monitoring & Logging

The system supports:

* Structured Logging
* Prediction Audit Trail
* Model Monitoring
* Drift Detection Alerts
* Health Checks
* Performance Tracking

---

## 🔐 Security Features

* API Key Authentication
* Request Validation
* Error Handling
* Environment-based Configuration
* Database-backed Logging
* Secure Deployment Ready

---

## 🧪 Testing

Run all tests:

```bash
pytest tests/ -v
```

Coverage:

```bash
pytest --cov=api --cov=src
```

---

## 📌 Future Enhancements

* Automated Model Retraining
* Kubernetes Deployment
* Prometheus Monitoring
* Grafana Dashboards
* Real-time Streaming Predictions
* Multi-Region Deployment
* Advanced Explainability Dashboard

---

## 👨‍💻 Author

**Abishek A**

B.Tech Artificial Intelligence & Machine Learning

---

## ⭐ Key Highlights

* End-to-End MLOps Pipeline
* Multi-Disease Prediction Platform
* Explainable AI using SHAP
* Drift Detection using Evidently AI
* MLflow Model Tracking
* DVC Dataset Versioning
* Dockerized Deployment
* Production-Ready Architecture

---

## 📜 License

This project is developed for educational, research, and learning purposes.
