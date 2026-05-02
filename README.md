# 🚨 Alert Incident Intelligence System

> **Intelligent incident management and response system powered by AI and machine learning**

---

## 🎯 Overview

Alert Incident Intelligence is a comprehensive platform designed to streamline incident detection, analysis, and resolution. It combines real-time alerting, AI-powered insights, SLA prediction, and automated responses to help teams manage incidents more effectively.

---

## 🏗️ Project Architecture

### 📦 Core Components

| Component | Description | Location |
|-----------|-------------|----------|
| 🖥️ **Backend** | FastAPI server with REST API & data processing | `/backend` |
| 🎨 **Frontend** | Next.js web dashboard | `/frontend` |
| 🤖 **AI/ML** | Machine learning models & inference pipelines | `/ai` |
| 💬 **Chat** | AI-powered incident chat interface (Kenex) | `/chat-kenex` |
| 📊 **SLA Model** | Incident SLA prediction & forecasting | `/sla-model` |
| 🔄 **Pipelines** | ETL & data orchestration | `/pipelines` |
| 🚀 **Infra** | Docker & deployment configurations | `/infra` |
| 📡 **Observability** | Monitoring & logging setup | `/observability` |

---

## 📋 Features

✨ **Real-time Incident Alerts** - Monitor and capture incidents from multiple sources
🤖 **AI-Powered Analysis** - Intelligent incident classification and root cause analysis  
⏱️ **SLA Predictions** - Machine learning models to predict incident resolution times  
💬 **Conversational AI** - Chat interface for incident details and recommendations  
🔍 **RAG Pipeline** - Retrieval-augmented generation for incident knowledge base  
📊 **Advanced Analytics** - Dashboards and metrics for incident trends  
🔐 **Data Processing** - Multi-stage data pipeline (Bronze → Silver → Gold)  
🐳 **Containerized** - Docker & Docker Compose for easy deployment  

---

## 🚀 Quick Start

### Prerequisites
- 🐍 Python 3.10+
- 📦 Node.js 18+
- 🐳 Docker & Docker Compose
- 🗄️ PostgreSQL (optional, can use DuckDB)

### Setup Backend
```bash
cd backend
pip install -r requirements.txt
python -m app.main
```

### Setup Frontend
```bash
cd frontend
npm install
npm run dev
```

### Setup Chat Interface
```bash
cd chat-kenex
pip install -r requirements.txt
python app.py
```

### Run with Docker
```bash
docker-compose up -d
```

---

## 📁 Directory Structure

```
Alert_Incident_Intelligence/
├── 🖥️  backend/              # FastAPI application & core logic
│   ├── app/                 # Main application code
│   │   ├── api/            # API endpoints (v1, v2, etc.)
│   │   ├── core/           # Core configurations
│   │   ├── db/             # Database models & connections
│   │   ├── ml/             # ML model integration
│   │   ├── schemas/        # Pydantic schemas
│   │   └── services/       # Business logic services
│   ├── tests/              # Backend tests
│   └── alembic/            # Database migrations
│
├── 🎨 frontend/             # Next.js web application
│   ├── src/                # Source code
│   │   ├── app/           # Pages & layouts
│   │   ├── components/    # React components
│   │   ├── features/      # Feature-specific code
│   │   └── services/      # API clients
│   └── public/            # Static assets
│
├── 🤖 ai/                   # ML & AI components
│   ├── training/           # Model training scripts
│   ├── inference/          # Prediction serving
│   ├── rag/               # RAG pipeline
│   └── prompts/           # LLM prompts
│
├── 💬 chat-kenex/          # Chat interface
│   ├── app.py             # Flask/FastAPI app
│   ├── rag_pipeline.py    # RAG implementation
│   └── data/              # Training data
│
├── 📊 sla-model/           # SLA prediction models
│   ├── train_model.py     # Model training
│   └── SLA_Prediction_Model.ipynb
│
├── 🔄 pipelines/           # ETL & orchestration
│   ├── etl/               # Data transformation
│   ├── ingestion/         # Data ingestion
│   └── orchestration/     # Workflow orchestration
│
├── 📡 infra/               # Infrastructure
│   ├── docker/            # Dockerfile templates
│   ├── compose/           # Docker Compose configs
│   └── deploy/            # Deployment scripts
│
├── 📊 data/                # Data warehouse
│   ├── raw/               # Raw input data
│   ├── processed/         # Processed datasets
│   ├── training/          # Training datasets
│   └── warehouse/         # Data warehouse (DuckDB)
│
└── 📚 docs/                # Documentation
```

---

## 🔧 Configuration

### Environment Variables
Create a `.env` file in the project root:

```env
DATABASE_URL=postgresql://user:password@localhost/incidents
REDIS_URL=redis://localhost:6379
OPENAI_API_KEY=your_key_here
LOG_LEVEL=INFO
```

### Database Setup
```bash
# Run migrations
cd backend
alembic upgrade head
```

---

## 🧪 Testing

### Backend Tests
```bash
cd backend
pytest tests/
```

### Frontend Tests
```bash
cd frontend
npm test
```

### End-to-End Tests
```bash
cd tests/e2e
pytest
```

---

## 🐳 Docker Deployment

### Build Images
```bash
docker-compose build
```

### Start Services
```bash
docker-compose up -d
```

### View Logs
```bash
docker-compose logs -f
```

### Stop Services
```bash
docker-compose down
```

---

## 📊 Data Pipeline

```
Raw Data Sources
    ↓
[Ingestion] - Bronze Layer
    ↓
[Transformation] - Silver Layer
    ↓
[Aggregation] - Gold Layer
    ↓
ML Models & Analytics
```

**Data Sources:**
- 🌐 Cloud incidents (AWS, Azure, GCP)
- 🔒 Security incidents
- 🌍 Networking incidents
- ☁️ Runbooks & resolution docs

---

## 🤖 AI/ML Models

### 1️⃣ SLA Prediction Model
Predicts incident resolution time and SLA breach probability
- **Location:** `/sla-model`
- **Output:** `sla_predictions_results.csv`

### 2️⃣ Incident Classification
Classifies incidents by type and severity
- **Location:** `/ai/training`

### 3️⃣ RAG (Retrieval-Augmented Generation)
Retrieves relevant documentation and generates responses
- **Location:** `/ai/rag` & `/chat-kenex/rag_pipeline.py`

---

## 📖 API Documentation

### Backend API
```
Base URL: http://localhost:8000/api/v1

📍 Endpoints:
  GET    /incidents         # List all incidents
  POST   /incidents         # Create incident
  GET    /incidents/{id}    # Get incident details
  PATCH  /incidents/{id}    # Update incident
  DELETE /incidents/{id}    # Delete incident
  
  GET    /sla/predict       # Predict SLA metrics
  GET    /analytics/metrics # Get analytics
```

### OpenAPI Docs
- Swagger UI: `http://localhost:8000/docs`
- ReDoc: `http://localhost:8000/redoc`

---

## 🛠️ Development Workflow

### Branch Strategy
- `main` - Production ready
- `develop` - Development branch
- `feature/*` - Feature branches

### Commit Convention
```
feat: Add new feature
fix: Bug fix
docs: Documentation
test: Tests
refactor: Code refactoring
```

---

## 📊 Monitoring & Observability

### Logging
- 📝 Application logs: `/observability/logs`
- 📡 Metrics collection: `/observability/monitoring`

### Key Metrics
- 📈 Incident volume
- ⏱️ Mean Time To Resolution (MTTR)
- ✅ SLA compliance rate
- 🎯 Prediction accuracy

---

## 🤝 Contributing

1. 🍴 Fork the repository
2. 🌱 Create a feature branch (`git checkout -b feature/amazing-feature`)
3. 💾 Commit changes (`git commit -m 'Add amazing feature'`)
4. 📤 Push to branch (`git push origin feature/amazing-feature`)
5. 🔗 Open a Pull Request

---

## 📝 License

This project is licensed under the MIT License - see the LICENSE file for details.

---

## 👥 Support

- 📧 Email: support@example.com
- 🐛 Issues: [GitHub Issues](https://github.com/yourusername/repo/issues)
- 💬 Discussions: [GitHub Discussions](https://github.com/yourusername/repo/discussions)

---

## 🙏 Acknowledgments

- Thanks to all contributors
- Built with ❤️ for better incident management

---

**Last Updated:** May 2, 2026  
**Version:** 1.0.0  
⭐ If you find this helpful, please consider starring the repository!
