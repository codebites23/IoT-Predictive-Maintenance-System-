# 🔧 IoT Predictive Maintenance System

This repository implements a **real-time IoT Predictive Maintenance System** using:

* **Kafka** for real-time data streaming
* **Apache Spark** for distributed processing
* **AWS IoT Core** for cloud connectivity
* **Machine Learning models** tracked with **MLflow**

The system predicts equipment failures based on sensor data, enabling **proactive maintenance** and reducing downtime.

---

## 📌 Overview

The **IoT Predictive Maintenance System** continuously monitors sensor data from connected devices to identify early signs of equipment failure.

### Pipeline Overview:

```
IoT Sensors → Kafka → Spark → ML Model → MLflow → Alerts / Insights
```

Steps:

1. Simulate and stream sensor data to **Kafka**
2. Process data in real-time using **Apache Spark**
3. Integrate with **AWS IoT Core** for device management
4. Train and track machine learning models using **MLflow**
5. Predict potential failures before breakdowns occur

---

## 🔑 Key Components

### ☁️ AWS IoT Integration

* Secure device communication via **AWS IoT Core**
* Configuration stored in `aws_iot_config.json`
* Handles device authentication, message routing, and cloud monitoring

---

### 📡 Kafka Streaming

* `kafka_producer.py` simulates sensor data:

  * Temperature
  * Vibration
  * Pressure
* Kafka acts as a **real-time data backbone** enabling scalable ingestion and streaming analytics

---

### 🧹 Data Preprocessing

Handled by `preprocess_data.py`:

* **Missing value handling**
* **Data scaling and normalization**
* **Feature engineering** for predictive modeling
* Prepares clean datasets for training and inference

---

### 🤖 Machine Learning & MLflow

The `mlflow_experiment.py` script manages the ML lifecycle:

* **Model training and evaluation**
* **Experiment tracking** (metrics, parameters, artifacts)
* **Model versioning & registry**
* **Reproducibility** via `model_config.yaml`

Supported use cases:

* Failure classification
* Anomaly detection
* Predictive maintenance analytics

---

## ⚙️ Setup Instructions

### ✅ Requirements

* **Python 3.8+**
* **Apache Kafka** (local or cluster)
* **Apache Spark**
* **MLflow**
* **AWS Account** (for IoT Core integration)

---

### 🔧 Configuration

#### 1️⃣ Clone the Repository

```bash
git clone https://github.com/username/IoT-Predictive-Maintenance-System.git
cd IoT-Predictive-Maintenance-System
```

#### 2️⃣ Install Dependencies

```bash
pip install -r requirements.txt
```

#### 3️⃣ Configure Services

* Update `aws_iot_config.json` with AWS IoT Core credentials
* Modify configuration files:

  * `configs/kafka_config.yaml`
  * `configs/spark_config.yaml`
* Set ML parameters in:

  * `configs/model_config.yaml`

---

## ▶️ Usage

### 1️⃣ Start Kafka Producer

```bash
python scripts/kafka_producer.py
```

### 2️⃣ Preprocess Data

```bash
python scripts/preprocess_data.py
```

### 3️⃣ Run MLflow Experiment

```bash
python scripts/mlflow_experiment.py
```

Access the **MLflow UI** at:

```
http://localhost:5000
```

View model metrics, parameters, and registered versions.

---

## 🤝 Contributing

Contributions are welcome!

1. Fork the repository
2. Create a feature branch
3. Commit your changes
4. Submit a pull request

---

## 🙌 Acknowledgements

This project leverages open-source technologies:

* **Apache Kafka**
* **Apache Spark**
* **MLflow**
* **AWS IoT Core**

Special thanks to the open-source community for making scalable data systems accessible.

---

## 📝 License

This project is licensed under the **MIT License**.
