# Arya - Healthcare AI Platform 🏥

A comprehensive healthcare AI platform combining a FastAPI backend with an advanced ML-powered symptom checker for intelligent disease prediction and patient interaction.

---

## 🌟 Project Overview

**Arya** is a full-stack healthcare application that integrates:
- **Backend API**: FastAPI-based RESTful service with user authentication, chat management, and ML integration
- **ML Symptom Checker**: Conversational AI chatbot using transformer-based NLU and machine learning for disease prediction

The platform enables users to describe their symptoms in natural language, engage in intelligent conversations, and receive AI-powered disease predictions with confidence scores.

---

## 📁 Project Structure

```
Arya/
├── backend/                    # FastAPI Backend Service
│   ├── app/
│   │   ├── routers/           # API endpoints
│   │   │   ├── auth.py        # Authentication & authorization
│   │   │   ├── users.py       # User management
│   │   │   ├── chat.py        # Chat & messaging
│   │   │   ├── analysis.py    # Disease analysis
│   │   │   ├── dashboard.py   # User dashboard
│   │   │   ├── history.py     # Chat history
│   │   │   └── system.py      # System utilities
│   │   ├── services/
│   │   │   └── ml_service.py  # ML integration service
│   │   ├── main.py            # FastAPI application
│   │   ├── models.py          # Database models
│   │   ├── schemas.py         # Pydantic schemas
│   │   ├── database.py        # Database configuration
│   │   └── auth.py            # Authentication logic
│   ├── requirements.txt       # Python dependencies
│   ├── run_backend.bat        # Backend startup script
│   └── sql_app.db             # SQLite database
│
└── symptom-checker/           # ML Disease Prediction System
    ├── data/
    │   └── disease_symptom_data.csv
    ├── processed_data/        # Preprocessed data & models
    ├── models/                # Trained ML models
    ├── evaluation_results/    # Model performance metrics
    ├── chatbot.py            # CLI chatbot interface
    ├── symptom_extractor.py  # Transformer-based NLU
    ├── conversation_manager.py # Dialogue management
    ├── adaptive_questioning.py # Smart question selection
    ├── disease_models.py     # ML model implementations
    ├── symptom_processor.py  # Data preprocessing
    ├── predict.py            # Inference pipeline
    ├── train.py              # Model training
    └── requirements.txt      # ML dependencies
```

---

## 🎯 Key Features

### Backend (FastAPI)
- ✅ **User Authentication**: Email-based and OAuth (Google) support
- ✅ **User Profiles**: Age, gender, blood group tracking
- ✅ **Chat Management**: Multi-turn conversations with state tracking
- ✅ **ML Integration**: Seamless connection to symptom checker ML service
- ✅ **Analysis Storage**: Persistent storage of predictions and symptoms
- ✅ **RESTful API**: Comprehensive endpoints with Swagger documentation
- ✅ **CORS Support**: Cross-origin resource sharing enabled
- ✅ **SQLite Database**: Lightweight, file-based data persistence

### ML Symptom Checker
- 🤖 **Conversational AI**: Natural language symptom input
- 🧠 **Multiple ML Models**: Random Forest, XGBoost, MLP (Deep Learning)
- 🎯 **Transformer-based NLU**: Semantic symptom extraction using sentence-transformers
- 📊 **Adaptive Questioning**: Entropy-based intelligent follow-up questions
- 🔍 **Top-5 Predictions**: Ranked disease predictions with confidence scores
- ⚡ **High Accuracy**: Up to 81.6% accuracy (MLP), 92% top-5 accuracy
- 💬 **Multi-turn Dialogue**: Interactive symptom collection
- 🎨 **Rich CLI Interface**: Colorful, user-friendly terminal experience

---

## 🚀 Quick Start

### Prerequisites
- Python 3.8-3.11
- Anaconda/Miniconda (recommended)
- 4GB RAM minimum
- Git

### Installation

#### 1. Clone the Repository
```bash
git clone <repository-url>
cd Arya
```

#### 2. Setup Backend

```bash
cd backend

# Create virtual environment
python -m venv venv

# Activate environment
# Windows:
venv\Scripts\activate
# Linux/Mac:
source venv/bin/activate

# Install dependencies
pip install -r requirements.txt

# Run backend server
run_backend.bat
# Or manually:
uvicorn app.main:app --reload --port 8000
```

Backend will be available at: `http://localhost:8000`
- API Documentation: `http://localhost:8000/swagger`
- Interactive docs: `http://localhost:8000/docs`

#### 3. Setup ML Symptom Checker

```bash
cd symptom-checker

# Create conda environment
conda create -n symptomchecker python=3.10 -y
conda activate symptomchecker

# Install dependencies
pip install -r requirements.txt

# Download dataset (one-time)
# Get from: https://www.kaggle.com/datasets/dhivyeshrk/diseases-and-symptoms-dataset
# Place in: data/disease_symptom_data.csv

# Train models (one-time, ~2 hours)
python train.py

# Run chatbot
python chatbot.py
```

---

## 💻 Usage

### Backend API

#### Start the Server
```bash
cd backend
run_backend.bat
```

#### Key Endpoints

**Authentication**
- `POST /auth/register` - Register new user
- `POST /auth/login` - User login
- `POST /auth/google` - Google OAuth login

**Chat**
- `POST /chat` - Create new chat session
- `POST /chat/{chat_id}/message` - Send message
- `GET /chat/{chat_id}` - Get chat history
- `GET /chat/{chat_id}/status` - Get chat status
- `DELETE /chat/{chat_id}` - Delete chat

**User Management**
- `GET /users/me` - Get current user
- `PUT /users/me` - Update user profile
- `GET /users/me/profile` - Get user profile
- `PUT /users/me/profile` - Update profile details

**Analysis**
- `GET /analysis` - Get all analyses
- `GET /analysis/{analysis_id}` - Get specific analysis

**Dashboard**
- `GET /dashboard/stats` - Get user statistics

**History**
- `GET /history` - Get chat history

### ML Chatbot

#### Interactive Mode
```bash
python chatbot.py
```

#### Choose Model
```bash
# XGBoost (default, recommended)
python chatbot.py --model xgboost

# Random Forest
python chatbot.py --model random_forest

# MLP (Deep Learning)
python chatbot.py --model mlp
```

#### Example Conversation
```
🏥 Welcome to the Disease Prediction Assistant!

🤖 Bot: Please describe your symptoms.

> I have a really bad headache and feel dizzy

🤖 Bot: I understand you're experiencing:
  • Headache
  • Dizziness

  Add more symptoms? (yes/no)

> yes, also very tired

🤖 Bot: Added: Fatigue
  Add more? (yes/no)

> no

🔍 DISEASE PREDICTION RESULTS

Symptoms analyzed: Headache, Dizziness, Fatigue

1. Migraine          ████████████████░░░░ 87.3%
2. Hypertension      ██████████░░░░░░░░░░ 65.2%
3. Vertigo           ████████░░░░░░░░░░░░ 58.4%
4. Tension Headache  ██████░░░░░░░░░░░░░░ 52.1%
5. Anemia            ████░░░░░░░░░░░░░░░░ 45.7%

⚕️  Please consult a healthcare professional.
```

#### Chatbot Commands
| Command | Action |
|---------|--------|
| `help` | Show available commands |
| `review` | List all collected symptoms |
| `more` / `yes` | Add more symptoms |
| `predict` / `no` / `done` | Get disease predictions |
| `reset` / `new` | Start new consultation |
| `exit` / `quit` | Exit chatbot |

---

## 🏗️ Architecture

### Backend Architecture

```
┌─────────────┐
│   Client    │
└──────┬──────┘
       │ HTTP/REST
       ▼
┌─────────────────────────────────────┐
│         FastAPI Backend             │
│  ┌───────────────────────────────┐  │
│  │      API Routers              │  │
│  │  • Auth  • Users  • Chat      │  │
│  │  • Analysis  • Dashboard      │  │
│  └───────────┬───────────────────┘  │
│              │                       │
│  ┌───────────▼───────────────────┐  │
│  │    Business Logic Layer       │  │
│  │  • Authentication             │  │
│  │  • Chat Management            │  │
│  │  • ML Service Integration     │  │
│  └───────────┬───────────────────┘  │
│              │                       │
│  ┌───────────▼───────────────────┐  │
│  │      Database Layer           │  │
│  │  • SQLAlchemy ORM             │  │
│  │  • SQLite Database            │  │
│  └───────────────────────────────┘  │
└─────────────┬───────────────────────┘
              │ HTTP
              ▼
      ┌───────────────┐
      │  ML Service   │
      │ (Port 8081)   │
      └───────────────┘
```

### ML System Architecture

```
User Input → Symptom Extractor (Transformer NLU)
           ↓
    Conversation Manager (Dialogue State)
           ↓
    [Uncertainty Check] ←──┐
           ↓               │
    [Adaptive Selector] ───┘ (Follow-up Loop)
           ↓
    Symptom List → Inference Pipeline
           ↓
    ML Model (RF/XGBoost/MLP)
           ↓
    Top-5 Predictions → Formatted Display
```

### Database Schema

**Users**
- id, name, email, password_hash, auth_provider, created_at, last_login_at

**UserProfiles**
- id, user_id, age, gender, blood_group, updated_at

**Chats**
- id, user_id, status, created_at, closed_at, is_deleted

**Messages**
- id, chat_id, sender, message_type, content, created_at

**Analyses**
- id, user_id, chat_id, symptoms, predicted_at, model_version

**AnalysisPredictions**
- id, analysis_id, disease_name, probability

**SystemLogs**
- id, log_type, reference_id, message, created_at

---

## 🤖 ML Models

### Model Performance

| Model | Accuracy | Top-5 Accuracy | Speed | Size |
|-------|----------|----------------|-------|------|
| Random Forest | 75.2% | 91.4% | Fast | 1.4 GB |
| **XGBoost** ⭐ | ~78-80% | ~92% | Medium | 56 MB |
| MLP (Deep Learning) | 81.6% | ~90% | Slower | Small |

**Recommended**: XGBoost for best balance of accuracy, speed, and size.

### Technical Details

**Data Processing**
- Dataset: 190MB, 377 symptoms, multiple diseases
- Feature Engineering: 488 features (original + derived)
- Train/Val/Test Split: 70/15/15 stratified
- Preprocessing: Scaling, PCA, system grouping

**NLU System**
- Model: `sentence-transformers/all-MiniLM-L6-v2`
- Embedding Dimension: 384
- Similarity: Cosine similarity
- Threshold: 0.4 (configurable)
- Features: Synonym recognition, negation handling, confidence scoring

**Adaptive Questioning**
- Information Gain: Reduces diagnosis uncertainty
- Extreme Selection: Prioritizes high-impact symptoms
- Active Follow-up: Requests clarification when confidence is low
- Uncertainty Metrics: Entropy and probability margins

---

## 🔧 Configuration

### Backend Configuration

**Database**: SQLite (default)
- Location: `backend/sql_app.db`
- Can be configured in `backend/app/database.py`

**ML Service URL**: 
- Default: `http://localhost:8081`
- Configure in `backend/app/services/ml_service.py`

**CORS**:
- Currently allows all origins (`*`)
- Modify in `backend/app/main.py` for production

### ML Configuration

**Model Selection**:
- Default: XGBoost
- Change via command-line argument: `--model <model_name>`

**NLU Threshold**:
- Default: 0.4
- Adjust in `symptom_extractor.py`

---

## 📊 API Documentation

Once the backend is running, access interactive API documentation:

- **Swagger UI**: http://localhost:8000/swagger
- **ReDoc**: http://localhost:8000/redoc

---

## 🧪 Testing

### Backend Tests
```bash
cd backend
run_tests.bat
# Or manually:
pytest
```

### ML Model Evaluation
```bash
cd symptom-checker
python evaluation_framework.py
```

Results will be saved in `evaluation_results/` directory.

---

## 📦 Dependencies

### Backend
```
fastapi
uvicorn
sqlalchemy
pydantic
python-jose[cryptography]
passlib[bcrypt]
python-multipart
httpx
pytest
pytest-cov
```

### ML Symptom Checker
```
numpy
pandas
scikit-learn
xgboost
torch
transformers
sentence-transformers
faiss-cpu
matplotlib
seaborn
colorama
streamlit
```

See respective `requirements.txt` files for complete dependency lists.

---

## ⚠️ Important Notes

### Medical Disclaimer
**This is NOT medical advice.** This application is for informational and educational purposes only. Always consult qualified healthcare professionals for:
- Diagnosis
- Treatment
- Medical emergencies
- Any health concerns

### Limitations
- Predictions based on patterns, not medical knowledge
- No consideration of medical history, age, demographics
- Limited to diseases in training dataset
- Cannot detect emergencies reliably

### Best Practices
- ✅ Be specific with symptom descriptions
- ✅ Provide multiple symptoms for accuracy
- ✅ Use as a preliminary reference only
- ✅ Always seek professional medical care

---

## 🔮 Future Enhancements

### Backend
- [ ] PostgreSQL support for production
- [ ] Redis caching for performance
- [ ] WebSocket support for real-time chat
- [ ] Advanced analytics dashboard
- [ ] Email notifications
- [ ] Rate limiting and security enhancements

### ML System
- [ ] Multi-language support
- [ ] Voice input/output
- [ ] Web interface (React + FastAPI)
- [ ] Medical history integration
- [ ] Follow-up action suggestions
- [ ] Emergency symptom detection
- [ ] Explanation system (SHAP values)
- [ ] Mobile app

---

## 📖 Additional Documentation

### Backend
- API documentation available at `/swagger` when running
- Database schema in `backend/app/models.py`

### ML System
- **Quick Start**: `symptom-checker/QUICKSTART.md`
- **Model Comparison**: `symptom-checker/MODEL_COMPARISON.md`
- **Manager Summary**: `symptom-checker/MANAGER_SUMMARY.md`
- **Detailed README**: `symptom-checker/README.md`

---

## 🙏 Acknowledgments

- **Dataset**: [Kaggle Diseases and Symptoms Dataset](https://www.kaggle.com/datasets/dhivyeshrk/diseases-and-symptoms-dataset)
- **NLU Model**: [sentence-transformers](https://www.sbert.net/)
- **ML Libraries**: scikit-learn, XGBoost, PyTorch
- **Backend Framework**: FastAPI

---

## 📧 Support

For issues or questions:
1. Check the respective README files in `backend/` and `symptom-checker/`
2. Review API documentation at `/swagger`
3. Ensure all dependencies are installed
4. Verify database and model files are present

---

## 🚀 Getting Started Checklist

- [ ] Clone repository
- [ ] Setup backend virtual environment
- [ ] Install backend dependencies
- [ ] Run backend server
- [ ] Setup ML conda environment
- [ ] Install ML dependencies
- [ ] Download dataset
- [ ] Train ML models
- [ ] Run chatbot
- [ ] Test API endpoints
- [ ] Explore Swagger documentation

---

**Ready to use?** 
1. Start backend: `cd backend && run_backend.bat`
2. Start chatbot: `cd symptom-checker && python chatbot.py`

🎉 **Welcome to Arya - Your Healthcare AI Platform!** 🏥
