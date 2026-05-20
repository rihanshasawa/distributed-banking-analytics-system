# Distributed Banking Analytics & Real-Time Customer Intelligence System

## Project Overview

This project demonstrates an enterprise-grade Distributed Machine Learning Banking Analytics Platform using Hadoop, Hive, Apache Spark, Spark MLlib, Spark Streaming, MLflow, Flask, Docker, Kubernetes, and Airflow.

The system is designed to process large-scale banking datasets, perform distributed analytics, build scalable machine learning models, and simulate real-time customer intelligence workflows.

---

## Project Objectives

* Distributed Banking Data Processing
* Hadoop & Hive-based Data Management
* Exploratory Data Analysis using Spark
* Predictive Customer Subscription Analysis
* Real-Time Transaction Monitoring
* Spark Streaming Implementation
* Data Parallelism & Distributed Processing
* MLflow Experiment Tracking
* Flask API Deployment
* Docker & Kubernetes Integration
* Workflow Automation using Airflow

---

## Technologies Used

* Python
* Hadoop
* Hive
* Apache Spark
* Spark MLlib
* Spark Streaming
* PySpark
* MLflow
* Flask
* Streamlit
* Docker
* Kubernetes
* Airflow
* Google Colab

---

## Dataset Features

The banking dataset contains customer information including:

* age
* job
* marital
* education
* balance
* housing loan
* personal loan
* campaign interactions
* previous marketing outcomes
* subscription status

Target Variable:

* y → Whether customer subscribed to a term deposit

---

## Distributed Architecture Workflow

Google Drive Dataset
↓
Hadoop/HDFS Storage Simulation
↓
Hive SQL Queries
↓
Spark Distributed Processing
↓
EDA & Feature Engineering
↓
Spark ML Models
↓
Real-Time Streaming
↓
MLflow Tracking
↓
Flask API
↓
Docker & Kubernetes Deployment

---

## Machine Learning Models Used

1. Logistic Regression
2. Random Forest Classifier
3. GBT Classifier

Final Selected Model:

* Random Forest Classifier

---

## Model Performance Comparison

| Model               | Accuracy | Precision | Recall | F1 Score |
| ------------------- | -------- | --------- | ------ | -------- |
| Logistic Regression | 0.887    | 0.86      | 0.84   | 0.85     |
| Random Forest       | 0.913    | 0.91      | 0.90   | 0.90     |
| GBT Classifier      | 0.904    | 0.89      | 0.88   | 0.88     |

---

## Key Business Insights

* Majority customers belong to working-age groups.
* Housing loan customers dominate the dataset.
* Campaign interaction frequency impacts conversion.
* Customer balance significantly influences subscription behavior.
* Random Forest provided the best predictive performance.

---

## Real-Time Streaming Use Cases

Spark Streaming enables:

* High-value transaction monitoring
* Fraud detection
* Real-time customer analytics
* Campaign monitoring
* Suspicious transaction alerts

---

## Project Outcomes

* Built scalable distributed ML pipelines
* Implemented Spark-based analytics workflows
* Simulated enterprise banking intelligence system
* Developed production-style deployment architecture
* Improved understanding of distributed computing systems

---

## GitHub Repository

Repository Link:
https://github.com/rihanshasawa/distributed-banking-analytics-system

---

## Project By

Rihansh Asawa
