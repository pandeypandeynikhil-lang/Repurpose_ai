#  Repurpose.ai

> AI-powered pharmaceutical repurposing and market intelligence platform built with FastAPI, LangGraph, React, and Gemini AI.

---

##  Overview

Repurpose.ai is an agentic AI platform designed for:

- Pharmaceutical market analysis
- Drug repurposing workflows
- Clinical trial intelligence
- AI-assisted research pipelines
- Automated PDF report generation
- Vector-search powered knowledge retrieval
- Multi-agent orchestration using LangGraph

The platform combines a FastAPI backend with a React + Vite frontend to provide a scalable pharmaceutical intelligence ecosystem.

---

#  System Architecture

```text
┌─────────────────────────────┐
│        Frontend             │
│     React + Vite SPA        │
│        (Port 5173)          │
└──────────────┬──────────────┘
               │
               │ HTTP / REST / WebSocket
               │
┌──────────────▼──────────────┐
│         Backend             │
│    FastAPI + LangGraph      │
│         (Port 8000)         │
└──────────────┬──────────────┘
               │
     ┌─────────┼─────────┐
     │         │         │
     ▼         ▼         ▼
 Gemini AI   ChromaDB   MongoDB/Supabase
```

---

#  Features

##  AI & Agentic Features

- Multi-agent pharmaceutical analysis
- LangGraph workflow orchestration
- Gemini-powered LLM pipelines
- Clinical trial intelligence tools
- Drug repurposing engine
- PDF & report generation

---

##  Knowledge & Retrieval

- ChromaDB vector storage
- Semantic search
- Knowledge base APIs
- File ingestion pipeline
- Research document indexing

---

##  Platform Features

- JWT Authentication
- WebSocket live updates
- File-based caching
- Optional MongoDB support
- Optional Supabase integration

---

#  Tech Stack

## Backend
- FastAPI
- LangGraph
- Gemini AI
- ChromaDB
- SQLAlchemy
- Supabase
- MongoDB
- WebSockets

## Frontend
- React
- Vite
- Firebase
- ESLint
- Nginx deployment support

---

#  Project Structure

```text
Repurpose_ai/
├── backend/                                      # FastAPI Backend
│   ├── __pycache__/
│   ├── app/                                      # Core backend application
│   ├── data/                                     # Cached data, vector DBs, generated assets
│   ├── database/                                 # Database configs and migrations
│   ├── logs/                                     # Application logs
│   ├── templates/                                # HTML/Jinja templates
│   ├── venv/                                     # Python virtual environment
│   │
│   ├── .env
│   ├── .env.example
│   ├── .gitignore
│   ├── AGENT_AUDIT_AN...                         # Agent audit / analytics artifacts
│   ├── main.py                                   # FastAPI entry point
│   ├── README.md
│   └── requirements.txt
│
├── frontend/                                     # React + Vite Frontend
│   ├── node_modules/
│   ├── public/                                   # Static assets
│   ├── src/                                      # Frontend source code
│   │
│   ├── .env
│   ├── .env.example
│   ├── .gitignore
│   ├── DEPLOY.md
│   ├── eslint.config.js
│   ├── firebase.json
│   ├── index.html
│   ├── nginx.conf
│   ├── package-lock.json
│   ├── package.json
│   ├── README.md
│   ├── vercel.json
│   ├── vite-env.d.ts
│   └── vite.config.js
│
├── README.md
└── SETUP.md
```

---

#  Backend Setup

## 1️ Navigate to Backend

```bash
cd backend
```

---

## 2️ Create Virtual Environment

### Windows PowerShell

```powershell
py -3.11 -m venv venv
.\venv\Scripts\Activate.ps1
```

### macOS/Linux

```bash
python3 -m venv venv
source venv/bin/activate
```

---

## 3️ Install Dependencies

```bash
pip install -r requirements.txt --use-deprecated=legacy-resolver
```

---

## 4️ Configure Environment Variables

Create `.env`

```env
PORT=8000
FRONTEND_URL=http://localhost:5173

GEMINI_API_KEY=your_api_key
```

---

## 5️ Run Backend

```bash
python -m uvicorn main:app --reload
```

Backend runs on:

```text
http://localhost:8000
```

---

#  Frontend Setup

## 1️ Navigate to Frontend

```bash
cd frontend
```

---

## 2️ Install Dependencies

```bash
npm install
```

---

## 3️ Configure Frontend Environment

Create `.env`

```env
VITE_API_URL=http://localhost:8000
```

---

## 4️ Run Frontend

```bash
npm run dev
```

Frontend runs on:

```text
http://localhost:5173
```

---

#  API Documentation

Once backend is running:

| Docs | URL |
|---|---|
| Swagger UI | `http://localhost:8000/docs` |
| ReDoc | `http://localhost:8000/redoc` |

---

#  Core Backend Modules

| Module | Purpose |
|---|---|
| `app/routes/` | API route handlers |
| `app/controllers/` | Request orchestration |
| `app/services/` | AI + business logic |
| `app/graph/` | LangGraph workflows |
| `database/` | DB configs & migrations |
| `templates/` | PDF rendering templates |

---

#  Troubleshooting

## Backend Issues

### Missing Module Errors

```bash
pip install -r requirements.txt --use-deprecated=legacy-resolver
```

---

### Virtual Environment Problems

Recreate venv:

```powershell
Remove-Item -Recurse -Force venv

py -3.11 -m venv venv

.\venv\Scripts\Activate.ps1
```

---

### Uvicorn Issues

Always run:

```bash
python -m uvicorn main:app --reload
```

instead of:

```bash
uvicorn main:app --reload
```

---

#  Security Notes

- Never commit `.env`
- Keep API keys private
- Use separate environments for production/dev

---

#  Contributors

Repurpose.ai Contributors & Collaborators

---
## Thank You!