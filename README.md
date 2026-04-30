# SentimentOps – End-to-End MLOps Pipeline for Multilingual Sentiment Analysis

[![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)](https://www.python.org/)
[![Docker](https://img.shields.io/badge/Docker-Ready-blue.svg)](https://www.docker.com/)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.95+-green.svg)](https://fastapi.tiangolo.com/)
[![Uptime](https://img.shields.io/badge/Uptime-99.2%25-brightgreen.svg)]()

## 📋 Overview

**SentimentOps** is a production-grade MLOps sentiment analysis pipeline that delivers fault-tolerant, scalable multilingual sentiment classification at enterprise scale. The system processes event streams through a robust ML pipeline with automated retraining triggers, achieving **99.2% uptime** across 30-day deployment with **sub-120ms p95 latency** at 500 req/min throughput.

Built with a focus on reliability, observability, and performance optimization, SentimentOps demonstrates best practices in modern MLOps infrastructure.

---

## 🏗️ Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                     Event Streaming Layer                        │
│                         (Kafka)                                  │
└────────────────┬──────────────────────────────────────────────────┘
                 │
┌─────────────────────────────────────────────────────────────────┐
│                   MLOps Pipeline Layer                           │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐           │
│  │  DVC Data    │  │  W&B Exp     │  │   MLflow     │           │
│  │ Versioning   │  │  Tracking    │  │ Model Registry
│  └──────────────┘  └──────────────┘  └──────────────┘           │
└────────────────┬──────────────────────────────────────────────────┘
                 │
┌─────────────────────────────────────────────────────────────────┐
│                  Model Serving Layer                             │
│              (FastAPI + ONNX Runtime)                            │
│         4× Model Size Reduction (INT8 Quantisation)              │
└────────────────┬──────────────────────────────────────────────────┘
                 │
┌─────────────────────────────────────────────────────────────────┐
│                Deployment & Orchestration                        │
│        AWS Lambda + API Gateway + GitHub Actions                │
└────────────────┬──────────────────────────────────────────────────┘
                 │
┌─────────────────────────────────────────────────────────────────┐
│                 Monitoring & Observability                       │
│                    (Grafana Dashboard)                           │
│            Model Performance & System Metrics                    │
└─────────────────────────────────────────────────────────────────┘
```

---

## ✨ Key Features & Achievements

### 🎯 Core Capabilities

- **Fault-Tolerant Pipeline**: Kafka-based event streaming ensures reliable message delivery and distributed processing
- **Automated Drift Detection & Retraining**: Continuous monitoring with automatic model retraining triggers
- **99.2% Uptime SLA**: Production-grade reliability across 30-day deployment window
- **Sub-120ms P95 Latency**: Optimized inference at 500 req/min throughput
- **4× Model Size Reduction**: ONNX INT8 quantisation without quality loss

### 🚀 Performance Metrics

| Metric | Value |
|--------|-------|
| **Uptime** | 99.2% (30 days) |
| **P95 Latency** | < 120ms |
| **Throughput** | 500 req/min |
| **Model Size Reduction** | 4× |
| **Model Format** | ONNX INT8 Quantised |
| **Supported Languages** | 100+ (mBERT) |

---

## 🛠️ Tech Stack

### Core ML/AI
- **[mBERT](https://huggingface.co/google/mbert-base-uncased)** – Multilingual BERT model for 100+ languages
- **[HuggingFace](https://huggingface.co/)** – Model hosting and transformers library
- **[ONNX Runtime](https://onnxruntime.ai/)** – High-performance model inference with INT8 quantisation

### MLOps & Experimentation
- **[DVC](https://dvc.org/)** – Data version control and pipeline management
- **[MLflow](https://mlflow.org/)** – Model registry, tracking, and lifecycle management
- **[Weights & Biases (W&B)](https://wandb.ai/)** – Experiment tracking and collaborative analysis
- **[GitHub Actions](https://github.com/features/actions)** – CI/CD automation and automated retraining triggers

### Infrastructure & Deployment
- **[FastAPI](https://fastapi.tiangolo.com/)** – High-performance REST API framework
- **[Docker](https://www.docker.com/)** – Containerization for consistent deployments
- **[AWS Lambda](https://aws.amazon.com/lambda/)** – Serverless compute for scalable inference
- **[AWS API Gateway](https://aws.amazon.com/api-gateway/)** – Managed API endpoint
- **[Apache Kafka](https://kafka.apache.org/)** – Distributed event streaming

### Monitoring & Observability
- **[Grafana](https://grafana.com/)** – Real-time dashboards for model and system metrics
- **CloudWatch/Lambda Logs** – Centralized logging and monitoring

---

## 📦 Installation & Setup

### Prerequisites
- Python 3.8+
- Docker & Docker Compose
- Git
- AWS CLI (for Lambda deployment)
- DVC, MLflow, W&B CLI tools

### Local Development

```bash
# Clone repository
git clone https://github.com/yourusername/sentimentops.git
cd sentimentops

# Create virtual environment
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Setup DVC
dvc config core.autostage true

# Initialize MLflow
mlflow server --backend-store-uri sqlite:///mlflow.db

# Initialize W&B
wandb login
```

### Docker Deployment

```bash
# Build Docker image
docker build -t sentimentops:latest .

# Run container
docker run -p 8000:8000 sentimentops:latest
```

---

## 🚀 Pipeline Workflow

### 1. **Data Ingestion & Versioning**
```
Raw Data → DVC Tracking → Feature Engineering → Model Training
```

### 2. **Model Training & Experimentation**
- Train multilingual sentiment models using mBERT
- Track experiments with W&B
- Version models with MLflow
- Automated performance validation

### 3. **Model Optimization**
```
Trained Model → ONNX Conversion → INT8 Quantisation → Size: 1/4 (4× reduction)
                                                     → Latency: Sub-120ms
```

### 4. **Continuous Integration & Deployment**
- GitHub Actions triggers on model changes
- Automated testing and validation
- Deployment to AWS Lambda + API Gateway
- Performance monitoring and alerting

### 5. **Production Inference**
```
Kafka Event Stream → Lambda Function → FastAPI Handler → ONNX Runtime → Response
                                        (Quantised mBERT)
```

### 6. **Monitoring & Drift Detection**
- Grafana dashboards track model performance
- Automated drift detection triggers retraining
- System metrics and inference latency monitoring
- Alert system for anomalies

---

## 📊 API Endpoints

### Health Check
```http
GET /health
```
**Response**: `{"status": "healthy", "version": "1.0.0"}`

### Sentiment Analysis
```http
POST /predict
Content-Type: application/json

{
  "text": "I love this product!",
  "language": "en"
}
```
**Response**:
```json
{
  "sentiment": "positive",
  "confidence": 0.98,
  "processing_time_ms": 45
}
```

### Batch Prediction
```http
POST /predict/batch
Content-Type: application/json

{
  "texts": ["Great!", "Not bad", "Terrible"],
  "language": "en"
}
```

---

## 📈 Monitoring & Observability

### Grafana Dashboard Includes:
- **Model Metrics**: Accuracy, precision, recall, F1-score
- **System Metrics**: Request latency (p50, p95, p99), throughput, error rate
- **Infrastructure**: Lambda execution duration, memory usage, cold starts
- **Data Drift**: Model performance degradation tracking
- **Uptime**: Service availability and SLA metrics

### Automated Alerts
- Model accuracy drop > 2% threshold
- P95 latency exceeds 150ms
- Error rate > 0.5%
- Service unavailability

---

## 🔄 MLOps Workflow

### Automated Retraining Pipeline
1. **Trigger**: Drift detection or scheduled weekly retraining
2. **Data Collection**: Pull labeled data from production
3. **Validation**: Split into train/test with stratification
4. **Training**: Train new mBERT model with W&B logging
5. **Evaluation**: Compare metrics against current production model
6. **Registry**: Store in MLflow model registry with versioning
7. **Deployment**: Automatic deployment if performance improves

### Model Versioning
```
sentimentops-v1.0.0 (baseline)
├── language: multilingual
├── framework: pytorch → onnx
├── size: 439MB → 110MB (4× reduction)
├── accuracy: 94.2%
└── deployment: Lambda + API Gateway
```

---

## 🔧 Configuration

### Environment Variables
```bash
# MLflow
MLFLOW_TRACKING_URI=http://localhost:5000

# Weights & Biases
WANDB_PROJECT=sentimentops
WANDB_ENTITY=your-entity

# AWS
AWS_REGION=us-east-1
AWS_LAMBDA_FUNCTION_NAME=sentimentops-inference

# Model Configuration
MODEL_NAME=mbert-base-uncased
QUANTISATION_PRECISION=int8
BATCH_SIZE=32
```

### DVC Pipeline Configuration
```yaml
# dvc.yaml
stages:
  prepare:
    cmd: python src/data/prepare.py
    deps:
      - data/raw
    outs:
      - data/processed
  
  train:
    cmd: python src/models/train.py
    deps:
      - data/processed
    params:
      - train.epochs
      - train.batch_size
    outs:
      - models/sentiment_model.pkl
```

---

## 📝 Project Structure

```
sentimentops/
├── data/
│   ├── raw/              # Raw dataset (DVC tracked)
│   ├── processed/        # Processed features
│   └── .gitignore
├── models/
│   ├── trained/          # MLflow registry
│   └── quantised/        # ONNX INT8 quantised models
├── src/
│   ├── data/
│   │   ├── prepare.py
│   │   └── augment.py
│   ├── models/
│   │   ├── train.py
│   │   ├── predict.py
│   │   └── quantise.py
│   ├── api/
│   │   ├── main.py       # FastAPI app
│   │   ├── routes.py
│   │   └── schemas.py
│   └── monitoring/
│       ├── drift.py
│       └── metrics.py
├── tests/                # Unit & integration tests
├── .github/
│   └── workflows/
│       ├── train.yml
│       ├── deploy.yml
│       └── monitor.yml
├── docker/
│   ├── Dockerfile        # Production image
│   └── docker-compose.yml
├── notebooks/            # Jupyter exploration
├── dvc.yaml              # DVC pipeline
├── dvc.lock
├── requirements.txt
├── README.md
└── .dvc/

```

---

## 🧪 Testing

### Run Unit Tests
```bash
pytest tests/ -v
```

### Run Integration Tests
```bash
pytest tests/integration/ -v --docker-compose
```

### Load Testing
```bash
# Test at 500 req/min throughput
locust -f tests/load/locustfile.py --headless -u 500 -r 10 -t 60s
```

---

## 🚀 Deployment

### AWS Lambda Deployment
```bash
# Package and deploy
./scripts/deploy.sh --environment production

# Monitor deployment
aws lambda get-function --function-name sentimentops-inference
```

### GitHub Actions CI/CD

The pipeline automatically:
1. Runs tests on push
2. Builds Docker image
3. Trains and validates model
4. Deploys to Lambda if all checks pass
5. Monitors for performance regressions

---

## 📊 Model Card

| Attribute | Details |
|-----------|---------|
| **Model Name** | mBERT for Multilingual Sentiment |
| **Architecture** | BERT-base (110M parameters) |
| **Languages Supported** | 100+ |
| **Input** | Text (max 512 tokens) |
| **Output** | Sentiment class + confidence score |
| **Training Data** | Multilingual sentiment corpus |
| **Optimization** | ONNX INT8 Quantisation |
| **Framework** | PyTorch → ONNX Runtime |
| **Size** | 110MB (quantised) |
| **Latency** | < 120ms p95 |
| **Throughput** | 500 req/min per instance |

---

## 🔐 Security & Best Practices

- **Model Versioning**: All models tracked in MLflow with audit logs
- **Data Privacy**: No PII stored in logs; compliant with data regulations
- **API Security**: Rate limiting, input validation, CORS enabled
- **Infrastructure**: Private VPC, encrypted credentials via AWS Secrets Manager
- **Monitoring**: Continuous security scanning and threat detection

---

## 📚 Documentation

- [MLflow Documentation](https://mlflow.org/docs/latest/index.html)
- [DVC Documentation](https://dvc.org/doc)
- [W&B Documentation](https://docs.wandb.ai/)
- [FastAPI Guide](https://fastapi.tiangolo.com/tutorial/)
- [AWS Lambda Best Practices](https://docs.aws.amazon.com/lambda/latest/dg/best-practices.html)

---

## 🤝 Contributing

Contributions are welcome! Please follow these guidelines:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit changes (`git commit -m 'Add amazing feature'`)
4. Push to branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

---

## 📄 License

This project is licensed under the MIT License – see the [LICENSE](LICENSE) file for details.

---

## 👤 Author

**Your Name** – Machine Learning Engineer / MLOps Specialist

- 📧 Email: your.email@example.com
- 🔗 LinkedIn: [Your LinkedIn](https://linkedin.com/in/yourprofile)
- 🐙 GitHub: [@yourprofile](https://github.com/yourprofile)

---

## 🎯 Future Roadmap

- [ ] Multi-GPU training support for larger datasets
- [ ] Real-time model A/B testing framework
- [ ] Federated learning for privacy-preserving training
- [ ] Advanced drift detection with statistical tests
- [ ] Mobile model optimization for edge deployment
- [ ] Multi-language fine-tuning for domain-specific sentiment
- [ ] Kubernetes orchestration for horizontal scaling

---

## 📞 Support & Contact

For issues, questions, or suggestions:
- Open an issue on GitHub
- Check existing documentation
- Contact: your.email@example.com

---

**⭐ If you find this project helpful, please consider giving it a star!**

