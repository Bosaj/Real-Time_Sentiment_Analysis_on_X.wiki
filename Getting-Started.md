# Getting Started

## Prerequisites

- Docker & Docker Compose (for Kafka)
- Python 3.11 (for Spark/PySpark compatibility)
- MongoDB (local or Atlas)
- Java 11 (required by Spark)

## 1. Clone and configure environment

```bash
git clone https://github.com/Bosaj/Real-Time_Sentiment_Analysis_on_X.git
cd Real-Time_Sentiment_Analysis_on_X
cp .env.example .env
```

Edit `.env` with your own values — it is git-ignored and never committed:

```env
MONGO_URI=mongodb://localhost:27017/
GROQ_API_KEY=your_groq_api_key   # only needed for the optional LLM classification path
PYTHONIOENCODING=utf-8
HADOOP_HOME=C:\hadoop
PYSPARK_PYTHON=C:\path\to\python.exe
PYSPARK_DRIVER_PYTHON=C:\path\to\python.exe
```

**Never commit your real `.env` file** or paste a live `MONGO_URI` connection string anywhere in the repo — only `.env.example` (placeholder values) is meant to be tracked.

## 2. Install dependencies

```bash
pip install -r requirements.txt
```

See `requirements.txt` for the full pinned list (PySpark, kafka-python, Flask, PyMongo, pandas, python-dotenv, certifi, requests).

## 3. Start Kafka

```bash
docker-compose up -d
docker ps   # confirm 'kafka' (port 9092) and 'zookeeper' (port 2181) are running
```

## 4. Start MongoDB

Locally (`mongod --dbpath /path/to/data`) or point `MONGO_URI` in `.env` at a MongoDB Atlas cluster.

## 5. Train the models

```bash
cd Spark
python Spark-MLlib.py
```

This produces `IDF_V1/` (TF-IDF transformer), `V1/` (Logistic Regression classifier — best performer), and `NaiveBayes_Model_V1/` (backup model).

## 6. Start streaming and the web app

```bash
python KafkaSpark-Streaming.py
```

In a second terminal:

```bash
cd "Application - FLASK"
python main.py
```

Then open **http://127.0.0.1:5000**.

## How CI validates the project

[`.github/workflows/ci.yml`](../.github/workflows/ci.yml) runs on every push/PR to `main`. It does **not** spin up Kafka, Spark, or MongoDB — that requires live infrastructure this repo doesn't ship. Instead it checks that the code itself is sound:

- Installs all dependencies from `requirements.txt` (verifies they're resolvable/installable).
- Validates that every `.ipynb` notebook is structurally well-formed (via `nbformat`).
- Byte-compiles every `.py` script to catch syntax errors.
- Runs `flake8` in two passes: a strict pass that fails the build on real errors (syntax errors, undefined names), and a lenient pass that reports style issues without failing the build.
