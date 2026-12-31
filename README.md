# MediFLowAi_v2
# MediFlow AI 🏥
### An Intelligent Multi-Agent Hospital Discharge Workflow Management System

MediFlow AI is an AI-powered hospital workflow management platform designed to streamline and coordinate the patient discharge process. It brings together specialized AI agents, intelligent workflow automation, clinical insights and insurance operations in a unified system.

Traditional hospital discharge involves multiple departments working independently, often resulting in delays, fragmented communication and administrative overhead. MediFlow AI aims to address these challenges by connecting key discharge activities through a centralized, AI-assisted workflow.

---

## 🚀 Key Features

### 1. Intelligent Discharge Management
- AI-assisted patient discharge readiness detection.
- Doctor-led discharge approval workflow.
- Centralized monitoring of patient discharge status.
- Automated coordination of nursing, pharmacy and billing activities.
- Discharge activity tracking and workflow logs.

### 2. Multi-Agent AI Architecture
The platform incorporates specialized agents to support different hospital operations:

| AI Agent | Responsibility |
|---|---|
| Discharge Agent | Supports discharge readiness workflows. |
| Nursing Agent | Coordinates nursing tasks and discharge checklists. |
| Pharmacy Agent | Supports medication and prescription workflows. |
| Drug Interaction Agent | Checks potential drug-drug interactions. |
| Billing Agent | Supports billing-related discharge activities. |
| Insurance Agent | Assists with insurance-related operations. |
| Summary Agent | Generates patient discharge summaries. |
| Translation Agent | Supports multilingual documentation. |
| Analytics Agent | Provides analytical insights. |
| Chatbot Agent | Provides AI-powered conversational assistance. |
| Risk Predictor | Supports patient readmission-risk assessment. |
| Vitals Monitor | Identifies potential anomalies in patient vital readings. |

### 3. AI-Powered Clinical Insights
- Chest X-ray analysis using a pretrained DenseNet121 model.
- Prediction of multiple chest X-ray findings.
- Grad-CAM heatmap generation to visualize image regions influencing model predictions.
- Patient vital-sign monitoring and anomaly detection.
- Machine-learning-based readmission-risk prediction component.

### 4. Intelligent Insurance Operations
- Insurance claim workflow management.
- Document upload and parsing.
- OCR-based document processing.
- Insurance policy retrieval using Retrieval-Augmented Generation (RAG).
- Claim review, status tracking and audit events.
- Adapter-based integration structure for healthcare and insurance-related systems.

### 5. Automated Documentation
- Patient discharge summary generation.
- Nursing checklist management.
- Prescription-related workflow support.
- QR-code generation for patient information.
- Email-based notifications and communication.

### 6. Hospital Management Dashboards
- Centralized hospital command centre.
- Patient information and timeline views.
- Nursing dashboard.
- AI activity monitoring.
- Analytics dashboard.
- Insurance operations portal.
- Patient discharge summary interface.

---

## 🧠 System Architecture

MediFlow AI follows a modular full-stack architecture consisting of a React frontend, FastAPI backend, database layer and specialized AI/ML components.

```text
                    ┌─────────────────────────┐
                    │       React Frontend    │
                    │                         │
                    │  Hospital Dashboard     │
                    │  Command Centre         │
                    │  Nursing Dashboard      │
                    │  Insurance Portal       │
                    │  Analytics & AI Center  │
                    └────────────┬────────────┘
                                 │
                           REST API
                                 │
                    ┌────────────▼────────────┐
                    │      FastAPI Backend    │
                    │                         │
                    │  Patient Management     │
                    │  Discharge Workflows    │
                    │  Insurance Operations   │
                    │  Documentation          │
                    └────────────┬────────────┘
                                 │
                    ┌────────────▼────────────┐
                    │    AI Agent Layer       │
                    │                         │
                    │  Discharge Agent        │
                    │  Nursing Agent          │
                    │  Pharmacy Agent         │
                    │  Billing Agent          │
                    │  Insurance Agent        │
                    │  Summary & Translation  │
                    │  Analytics & Risk       │
                    └────────────┬────────────┘
                                 │
              ┌──────────────────┼──────────────────┐
              │                  │                  │
       ┌──────▼──────┐    ┌──────▼──────┐    ┌──────▼──────┐
       │  MongoDB    │    │ AI / ML     │    │ Insurance   │
       │             │    │ Components  │    │ Workflows   │
       │ Patient     │    │             │    │             │
       │ Records     │    │ DenseNet121 │    │ Claims      │
       │ Tasks       │    │ Grad-CAM    │    │ OCR         │
       │ Logs        │    │ RAG         │    │ Policy RAG  │
       └─────────────┘    └─────────────┘    └─────────────┘
```

---

## 🛠️ Technology Stack

| Layer | Technologies |
|---|---|
| Frontend | React 19, Vite, Tailwind CSS 4 |
| Backend | Python, FastAPI, Uvicorn |
| Database | MongoDB, PyMongo |
| AI & LLM | LangChain, LangGraph, Groq |
| Retrieval | ChromaDB, RAG |
| Machine Learning | Scikit-learn, NumPy |
| Deep Learning | PyTorch, TorchVision, TorchXRayVision |
| Explainable AI | Grad-CAM |
| Document Processing | ReportLab, Pillow |
| Utilities | QRCode, OpenCV, Python Dotenv |
| API Communication | REST APIs, Axios |

---

## 📂 Project Structure

```text
MediFlow-AI/
│
├── backend/
│   ├── agents/
│   │   ├── analytics_agent.py
│   │   ├── billing_agent.py
│   │   ├── chatbot_agent.py
│   │   ├── discharge_agent.py
│   │   ├── drug_interaction_agent.py
│   │   ├── insurance_agent.py
│   │   ├── nurse_agent.py
│   │   ├── pharmacy_agent.py
│   │   ├── qr_generator.py
│   │   ├── risk_predictor.py
│   │   ├── summary_agent.py
│   │   ├── translation_agent.py
│   │   ├── vitals_monitor.py
│   │   └── voice_notes_agent.py
│   │
│   ├── insurance/
│   │   ├── adapters/
│   │   ├── ocr/
│   │   ├── rag/
│   │   ├── workflow/
│   │   ├── claim_service.py
│   │   ├── models.py
│   │   ├── router.py
│   │   └── audit.py
│   │
│   ├── ml/
│   │   └── xray_diagnosis.py
│   │
│   ├── app.py
│   ├── database.py
│   ├── email_service.py
│   ├── model_access.py
│   ├── models.py
│   └── requirements.txt
│
├── frontend/
│   ├── public/
│   └── src/
│       ├── components/
│       │   └── insurance/
│       ├── pages/
│       ├── services/
│       ├── App.jsx
│       ├── main.jsx
│       └── index.css
│
└── README.md
```

---

## ⚙️ Installation and Setup

### Prerequisites

Make sure the following are installed:

- Python 3.10 or later
- Node.js and npm
- MongoDB
- Git

### 1. Clone the Repository

```bash
git clone https://github.com/realayushhx21/MediFLowAi_v2.git
cd MediFLowAi_v2
```

### 2. Backend Setup

Navigate to the backend directory:

```bash
cd backend
```

Create a virtual environment:

```bash
python -m venv venv
```

Activate the environment on Windows:

```powershell
venv\Scripts\activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Configure the required environment variables in a local `.env` file according to the configuration used by the backend. Do not commit API keys, passwords or database credentials.

Start the backend:

```bash
uvicorn app:app --reload
```

Backend runs at:

`http://127.0.0.1:8000`

Interactive API documentation:

`http://127.0.0.1:8000/docs`

### 3. Frontend Setup

Open another terminal and navigate to the frontend directory:

```bash
cd frontend
```

Install dependencies:

```bash
npm install
```

Start the development server:

```bash
npm run dev
```

Frontend runs at:

`http://localhost:5173`

---

## 🔄 Core Workflow

The platform is designed around a coordinated hospital discharge workflow:

1. **Patient Monitoring:** Patient information and vital readings are available through the hospital dashboard.
2. **Discharge Readiness:** The discharge workflow evaluates patients and identifies those ready for further discharge processing.
3. **Doctor Approval:** A doctor reviews and approves the discharge.
4. **Nursing Coordination:** Nursing tasks and discharge checklists are made available for completion.
5. **Pharmacy Coordination:** Medication and prescription-related workflows are supported.
6. **Billing and Insurance:** Billing and insurance operations can be managed through their respective workflows.
7. **Documentation:** Discharge summaries and supporting patient documents can be generated.
8. **Discharge Tracking:** Workflow activities and status updates are recorded for monitoring.

---

## 🔐 Configuration and Security

- Store API keys and credentials in environment variables.
- Keep `.env` files out of version control.
- Configure MongoDB connectivity before starting the backend.
- Use appropriate access controls and data protection practices before deploying with real patient information.

---

## ⚠️ Disclaimer

MediFlow AI is an academic and research-oriented project developed to explore AI-assisted hospital workflow automation and clinical decision-support concepts.

The chest X-ray analysis component is intended for research and educational demonstration only. It is not a certified diagnostic system and must not be used as a substitute for professional medical evaluation.

The platform should be tested, validated and reviewed for security, privacy, clinical safety and regulatory compliance before any real-world healthcare deployment.

---

## 🎯 Project Objective

The primary objective of MediFlow AI is to transform fragmented hospital discharge activities into a more coordinated, transparent and intelligent workflow.

By combining multi-agent AI orchestration, machine learning, document intelligence and centralized hospital dashboards, the project explores how intelligent automation can support healthcare teams and improve discharge workflow management.

---

## 👨‍💻 Contributors

Developed as a Final Year Major Project at **Vishwakarma Institute of Technology, Pune**.

---

⭐ If you find this project interesting, consider giving the repository a star!
