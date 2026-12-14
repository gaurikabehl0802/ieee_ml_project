# ieee_ml_project
# Real-Time Financial Fraud Detection System

An end-to-end Machine Learning-based financial fraud detection and transaction monitoring system that combines supervised learning, unsupervised anomaly detection, and real-time transaction streaming to identify suspicious financial activities while minimising false positives.

## 1. Project Overview

Financial fraud is an increasingly complex problem due to the growing volume of digital transactions and constantly evolving fraudulent patterns. Traditional rule-based fraud detection systems often struggle to identify sophisticated fraud patterns and may generate excessive false-positive alerts.

This project aims to develop an intelligent fraud detection framework that analyses financial transactions using multiple Machine Learning models, assigns risk scores, and generates alerts for suspicious activities in real time.

The system integrates three major Machine Learning approaches:

- **XGBoost:** Supervised classification of fraudulent and legitimate transactions.
- **Isolation Forest:** Unsupervised anomaly detection to identify unusual transaction patterns.
- **Autoencoder:** Deep learning-based anomaly detection using reconstruction error.

The outputs of these models are combined through a risk-scoring and decision engine to classify transactions into different risk categories.

## 2. Key Objectives

- Develop an intelligent financial fraud detection system using Machine Learning.
- Compare supervised and unsupervised fraud detection approaches.
- Implement a hybrid model combining multiple detection techniques.
- Minimise false-positive rates while maintaining high fraud detection recall.
- Develop a real-time transaction ingestion and monitoring pipeline.
- Generate automated alerts for suspicious transactions.
- Provide explainable predictions using SHAP.
- Monitor model performance and detect changes in transaction patterns.

## 3. System Architecture

The project consists of two interconnected pipelines.

### A. Model Training Pipeline

1. Historical transaction data collection.
2. Exploratory Data Analysis (EDA).
3. Data cleaning and preprocessing.
4. Feature engineering.
5. Training and validation.
6. Individual model development.
7. Model comparison and evaluation.
8. Ensemble development and threshold optimisation.
9. Model serialization and deployment.

### B. Real-Time Inference Pipeline

1. Incoming transactions are generated or received.
2. Kafka handles transaction ingestion and streaming.
3. The consumer retrieves transaction events.
4. Feature engineering generates the required model inputs.
5. Trained ML models analyse the transaction.
6. The risk-scoring engine calculates the final risk score.
7. Suspicious transactions generate alerts.
8. Transaction records and predictions are stored in PostgreSQL.
9. The dashboard displays real-time monitoring information.

## 4. Project Structure

```text
real-time-fraud-detection/
│
├── data/
│   ├── raw/
│   ├── processed/
│   └── sample/
│
├── notebooks/
│   ├── 01_data_exploration.ipynb
│   ├── 02_data_preprocessing.ipynb
│   ├── 03_feature_engineering.ipynb
│   ├── 04_xgboost_model.ipynb
│   ├── 05_isolation_forest.ipynb
│   ├── 06_autoencoder_model.ipynb
│   ├── 07_model_comparison.ipynb
│   └── 08_threshold_optimization.ipynb
│
├── src/
│   ├── data/
│   │   ├── load_data.py
│   │   ├── clean_data.py
│   │   ├── split_data.py
│   │   └── validate_data.py
│   │
│   ├── features/
│   │   ├── preprocessing.py
│   │   ├── feature_engineering.py
│   │   ├── velocity_features.py
│   │   ├── behavioral_features.py
│   │   └── feature_pipeline.py
│   │
│   ├── models/
│   │   ├── train_xgboost.py
│   │   ├── train_isolation_forest.py
│   │   ├── train_autoencoder.py
│   │   ├── ensemble.py
│   │   ├── predict.py
│   │   ├── evaluate.py
│   │   ├── explainability.py
│   │   └── threshold_optimizer.py
│   │
│   ├── ingestion/
│   │   ├── transaction_generator.py
│   │   ├── kafka_producer.py
│   │   ├── kafka_consumer.py
│   │   └── event_validator.py
│   │
│   ├── streaming/
│   │   ├── stream_processor.py
│   │   ├── transaction_window.py
│   │   ├── state_manager.py
│   │   └── alert_processor.py
│   │
│   ├── api/
│   │   ├── main.py
│   │   ├── schemas.py
│   │   ├── dependencies.py
│   │   ├── model_loader.py
│   │   └── routes/
│   │       ├── transactions.py
│   │       ├── predictions.py
│   │       ├── alerts.py
│   │       └── analytics.py
│   │
│   ├── database/
│   │   ├── connection.py
│   │   ├── models.py
│   │   ├── repository.py
│   │   └── migrations/
│   │
│   ├── monitoring/
│   │   ├── performance_monitor.py
│   │   ├── drift_detector.py
│   │   ├── metrics.py
│   │   └── logging_config.py
│   │
│   └── utils/
│       ├── config.py
│       ├── constants.py
│       └── helpers.py
│
├── artifacts/
│   ├── xgboost_model/
│   ├── isolation_forest/
│   ├── autoencoder/
│   ├── scaler/
│   └── feature_metadata/
│
├── dashboard/
│   ├── frontend/
│   │   ├── public/
│   │   └── src/
│   │       ├── components/
│   │       ├── pages/
│   │       ├── services/
│   │       └── App.jsx
│   │
│   └── README.md
│
├── tests/
│   ├── test_data.py
│   ├── test_features.py
│   ├── test_xgboost.py
│   ├── test_anomaly_detection.py
│   ├── test_ensemble.py
│   ├── test_api.py
│   └── test_streaming.py
│
├── scripts/
│   ├── train_all_models.py
│   ├── generate_transactions.py
│   ├── start_stream.py
│   └── evaluate_pipeline.py
│
├── infrastructure/
│   ├── Dockerfile
│   ├── docker-compose.yml
│   ├── init.sql
│   └── kafka/
│       └── create_topics.sh
│
├── docs/
│   ├── problem_statement.md
│   ├── system_architecture.md
│   ├── methodology.md
│   ├── database_schema.md
│   ├── API_documentation.md
│   └── results.md
│
├── .env.example
├── .gitignore
├── requirements.txt
├── README.md
└── main.py
```

## 5. Module Description

| Directory | Description |
|---|---|
| `data/` | Stores raw, processed and sample transaction datasets. |
| `notebooks/` | Contains Jupyter notebooks for EDA, preprocessing, model development and evaluation. |
| `src/data/` | Handles dataset loading, cleaning, validation and splitting. |
| `src/features/` | Implements preprocessing and transaction-level behavioural feature engineering. |
| `src/models/` | Contains model training, prediction, ensemble, evaluation and explainability modules. |
| `src/ingestion/` | Generates and ingests transaction events through Kafka. |
| `src/streaming/` | Processes incoming transactions and manages streaming-based anomaly detection and alerts. |
| `src/api/` | Provides REST APIs and WebSocket communication through FastAPI. |
| `src/database/` | Handles database connections, schemas and transaction persistence. |
| `src/monitoring/` | Monitors model performance, prediction metrics and data drift. |
| `src/utils/` | Contains shared configuration files, constants and utility functions. |
| `artifacts/` | Stores trained models, scalers and feature metadata. |
| `dashboard/` | Contains the frontend interface for transaction monitoring and analytics. |
| `tests/` | Contains unit and integration tests. |
| `scripts/` | Provides scripts for training, transaction generation and pipeline execution. |
| `infrastructure/` | Contains Docker configurations and infrastructure setup. |
| `docs/` | Stores technical documentation, methodology and experimental results. |

## 6. Machine Learning Models

### XGBoost

A supervised gradient-boosted decision tree algorithm trained on labelled transaction data to estimate the probability of fraud.

### Isolation Forest

An unsupervised anomaly detection algorithm that identifies transactions that deviate significantly from learned normal transaction patterns.

### Autoencoder

A neural network trained to reconstruct normal transaction patterns. Transactions with unusually high reconstruction errors are treated as potential anomalies.

### Hybrid Ensemble

The model predictions and anomaly scores are combined through a calibrated risk-scoring mechanism.

The final system produces:
- Fraud probability.
- Anomaly scores.
- Combined risk score.
- Risk classification.
- Explanation of suspicious features.

## 7. Dataset

The initial development phase uses publicly available transaction datasets.

| Dataset | Purpose |
|---|---|
| Credit Card Fraud Detection | Initial model training and evaluation |
| IEEE-CIS Fraud Detection | Advanced fraud detection experiments |
| PaySim | Account-level transaction simulation and streaming demonstrations |

Dataset sources:

- [Credit Card Fraud Detection](https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud)
- [IEEE-CIS Fraud Detection](https://www.kaggle.com/competitions/ieee-fraud-detection)
- [PaySim Mobile Money Dataset](https://www.kaggle.com/datasets/ealaxi/paysim1)

Datasets are not included directly in the repository unless redistribution is permitted. Users should download them from their respective sources.

Note: The anonymised credit card dataset and PaySim have different schemas and should be handled as separate experimental datasets. Account-level behavioural features are developed using datasets that provide the required account identifiers and transaction history.

## 8. Technology Stack

| Category | Technologies |
|---|---|
| Programming Language | Python |
| Data Processing | Pandas, NumPy |
| Machine Learning | Scikit-learn, XGBoost |
| Deep Learning | PyTorch |
| Data Visualisation | Matplotlib, Seaborn, Plotly |
| Explainable AI | SHAP |
| Streaming | Apache Kafka |
| Backend | FastAPI |
| Database | PostgreSQL |
| Frontend | React |
| Real-Time Communication | WebSockets |
| Experiment Tracking | MLflow |
| Deployment | Docker |

## 9. Evaluation Metrics

Due to the highly imbalanced nature of financial fraud datasets, model performance will be evaluated using multiple metrics rather than accuracy alone.

- Precision
- Recall
- F1-score
- Precision-Recall AUC
- ROC-AUC
- Confusion Matrix
- False Positive Rate
- False Negative Rate
- Prediction Latency
- Transaction Throughput

Special attention will be given to maintaining high fraud detection recall while minimising false-positive alerts.

## 10. Advanced Features

The proposed system aims to incorporate the following capabilities:

- **Real-Time Transaction Monitoring:** Continuous processing of incoming transactions using Kafka.
- **Hybrid Anomaly Detection:** Combining supervised and unsupervised Machine Learning techniques.
- **Explainable AI:** Identifying the features responsible for suspicious predictions using SHAP.
- **Behavioural Analysis:** Identifying unusual transaction patterns based on account history.
- **Adaptive Threshold Optimisation:** Selecting risk thresholds based on validation performance and operational requirements.
- **Data Drift Detection:** Identifying changes in transaction distributions.
- **Automated Alert Generation:** Generating risk-based alerts for suspicious transactions.
- **Performance Monitoring:** Tracking inference latency, throughput and model evaluation metrics.

## 11. Getting Started

### Prerequisites

- Python 3.10+
- Git
- Jupyter Notebook or Google Colab
- VS Code (recommended)
- PostgreSQL
- Apache Kafka (for streaming functionality)
- Node.js and npm (for the React frontend)
- Docker (recommended)

### Clone the repository

```bash
git clone https://github.com/your-username/real-time-fraud-detection.git

cd real-time-fraud-detection
```

### Create a virtual environment

```bash
python -m venv venv
```

Activate it:

Windows:

```bash
venv\Scripts\activate
```

Linux/macOS:

```bash
source venv/bin/activate
```

### Install dependencies

```bash
pip install -r requirements.txt
```

### Configure environment variables

Copy `.env.example` to `.env` and configure the required database and application settings.

Do not commit credentials or secret keys to GitHub.

### Start development

The recommended initial development sequence is:

1. Explore and preprocess the transaction dataset using notebooks.
2. Train and evaluate the individual Machine Learning models.
3. Develop the ensemble risk-scoring engine.
4. Save the trained model artifacts.
5. Build the transaction generator and streaming pipeline.
6. Integrate FastAPI and PostgreSQL.
7. Connect the frontend dashboard.
8. Run integration and performance tests.

## 12. Expected Outcome

The expected outcome is an integrated financial fraud detection prototype capable of:

- Analysing incoming financial transactions.
- Identifying potentially fraudulent transactions.
- Detecting unusual transaction behaviour.
- Generating risk scores and automated alerts.
- Explaining suspicious predictions.
- Monitoring transaction activity through a real-time dashboard.
- Evaluating model performance under different transaction patterns.

The system is intended as an academic research and demonstration prototype, not a production banking or payment authorisation system.

## 13. Future Scope

Potential extensions include:

- Graph Neural Networks for detecting interconnected fraudulent accounts.
- Federated Learning for privacy-preserving fraud detection.
- Reinforcement Learning for adaptive fraud decision policies.
- Advanced temporal models for sequential transaction analysis.
- Distributed streaming infrastructure for large-scale transaction processing.
- Model retraining using verified and continuously collected transaction labels.

## 14. Project Team

| Member | Responsibility |
|---|---|
| Member 1 | Data Engineering and Feature Engineering |
| Member 2 | Supervised Machine Learning |
| Member 3 | Unsupervised Learning and Ensemble Modelling |
| Member 4 | Backend Development and Streaming |
| Member 5 | Frontend Development and System Integration |

## 15. Project Status

**Development Status:** In Progress

This project is being developed in phases, beginning with dataset exploration and Machine Learning model development, followed by real-time streaming, backend integration and dashboard implementation.

---

*Built as a third-year Computer Science and Engineering major project exploring Machine Learning, anomaly detection, financial security and real-time data engineering.*
