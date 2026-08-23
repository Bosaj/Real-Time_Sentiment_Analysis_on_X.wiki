# Real-Time Sentiment Analysis on Twitter/X Streams

A real-time sentiment analysis web application that processes Twitter/X streams using Apache Kafka, Apache Spark MLlib, and a machine learning model, classifying each tweet as **Positive**, **Negative**, **Neutral**, or **Irrelevant**.

Tweets flow from a Kafka producer through a Spark Streaming job running a trained TF-IDF + Logistic Regression model, get persisted to MongoDB with metadata, and are surfaced through a Flask web dashboard with live predictions, a historical results table, and a manual tweet-submission form. A team project by ELHADJI Oussama, BEN ACHA Yassine, CHAKOR Abdellatif, and MENACH Achraf.

## Quick Links

- [Getting Started](Getting-Started) — prerequisites, environment setup, and how to run the full pipeline
- [Methodology](Methodology) — the ML pipeline, dataset, and evaluation results
- [FAQ](FAQ) — common questions about the architecture and setup
