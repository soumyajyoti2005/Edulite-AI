<div align="center">

# 📚 PadhloAI

**AI-powered education platform for rural India**

Upload your state-board textbooks → Chat with Vidya → Generate quizzes → Track progress

[![Python](https://img.shields.io/badge/Python-3.11-3776AB?style=flat-square&logo=python&logoColor=white)](https://python.org)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.111-009688?style=flat-square&logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com)
[![Gemini](https://img.shields.io/badge/Gemini-2.5_Flash-4285F4?style=flat-square&logo=google&logoColor=white)](https://aistudio.google.com)
[![ChromaDB](https://img.shields.io/badge/ChromaDB-0.5.3-FF6B35?style=flat-square)](https://trychroma.com)
[![License](https://img.shields.io/badge/License-MIT-22c55e?style=flat-square)](LICENSE)

</div>

---

## 📋 Table of Contents

| # | Section |
|---|---------|
| 01 | [Project Overview](#-project-overview) |
| 02 | [Features](#-features) |
| 03 | [Tech Stack](#-tech-stack) |
| 04 | [Architecture](#-architecture) |
| 05 | [System Flowcharts](#-system-flowcharts) |
| 06 | [Database Schema](#-database-schema) |
| 07 | [API Reference](#-api-reference) |
| 08 | [Installation Guide](#-installation-guide) |
| 09 | [Environment Variables](#-environment-variables) |
| 10 | [Frontend Pages](#-frontend-pages) |
| 11 | [RAG Pipeline Deep Dive](#-rag-pipeline-deep-dive) |
| 12 | [Security Model](#-security-model) |
| 13 | [Troubleshooting](#-troubleshooting) |
| 14 | [Production Deployment](#-production-deployment) |

---

## 🌟 Project Overview

**PadhloAI** (पढ़लो AI — *"Read it, AI"*) is a full-stack, open-source educational assistant built for students in rural and semi-urban India.

Students can upload their state-board textbooks and notes (PDF, TXT, MD), then:
- 💬 **Ask questions** to Vidya, the AI tutor, grounded only in their own materials
- 📝 **Generate notes & summaries** from any chapter
- 🧪 **Take auto-generated MCQ quizzes** with explanations and scoring
- 📊 **Track their progress** via an analytics dashboard

Designed for **low-bandwidth connections** — the entire frontend is vanilla HTML/CSS/JS with no build step.

---

## ✨ Features

### 🎓 Student Features

| Feature | Description |
|---------|-------------|
| **RAG Chat (Vidya)** | Context-aware tutor that retrieves top-3 relevant passages from your uploads via cosine similarity, then answers with Gemini |
| **Document Upload** | PDF, TXT, or MD files up to 20 MB. Text extracted with PyMuPDF (C-native, handles real textbook PDFs) |
| **Notes Generation** | Prompt Vidya to summarise chapters or topics; get structured notes instantly |
| **Quiz Generator** | One-click generates 5 MCQs with A–D options, correct answers, and explanations |
| **Quiz Scoring** | Instant percentage score, per-question feedback, all persisted for history |
| **Analytics Dashboard** | Visual score history, document usage, quiz trends over time |
| **Document Library** | List, preview, and delete files — deletion removes SQLite record AND all ChromaDB vectors |
| **Source Citations** | Every chat answer shows the exact text chunks used, with filenames, for transparency |

### ⚙️ Technical Features

| Feature | Description |
|---------|-------------|
| **Local CPU Embeddings** | FastEmbed with BAAI/bge-small-en-v1.5 (ONNX) — no GPU, no OpenAI embedding costs |
| **Persistent Vector Store** | ChromaDB with HNSW cosine similarity, persisted to disk across restarts |
| **Tenacity Retry Logic** | Gemini API calls retry up to 5× with exponential backoff (4s → 32s) |
| **Auto Swagger UI** | Interactive API docs auto-generated at `/docs` and `/redoc` |
| **JWT Auth + bcrypt** | Stateless HS256 JWT tokens, bcrypt password hashing |
| **Pydantic v2 Validation** | All request/response schemas validated including email on registration |
| **Async FastAPI** | Upload and chat endpoints are async; sync where SQLite requires it |

---

## 🛠 Tech Stack

### Backend

| Package | Version | Layer | Purpose |
|---------|---------|-------|---------|
| `fastapi` | 0.111.0 | Framework | ASGI web framework; routing, DI, OpenAPI docs |
| `uvicorn[standard]` | 0.30.1 | Server | ASGI server with hot-reload |
| `sqlalchemy` | 2.0.30 | Database | ORM for SQLite — users, documents, quiz_results |
| `pydantic[email]` | 2.7.1 | Validation | Request/response schemas + settings |
| `python-jose[cryptography]` | 3.3.0 | Auth | JWT encode/decode (HS256) |
| `passlib[bcrypt]` | 1.7.4 | Auth | Password hashing with bcrypt |
| `python-multipart` | 0.0.9 | Auth | Multipart form data for OAuth2 + file upload |
| `pymupdf` | ≥1.24.0 | PDF | C-native PDF text extraction |
| `chromadb` | 0.5.3 | Vector DB | Local persistent vector store (HNSW) |
| `fastembed` | ≥0.3.6 | AI / Embed | ONNX CPU embeddings — no PyTorch, no GPU |
| `langchain` / `langchain-community` | ≥0.2.x | AI / Text | RecursiveCharacterTextSplitter + FastEmbed wrapper |
| `google-generativeai` | 0.7.2 | AI / LLM | Gemini 2.5 Flash — answers + quiz generation |
| `tenacity` | 8.3.0 | Resilience | Exponential-backoff retries on Gemini rate limits |
| `httpx` | 0.27.0 | HTTP | Async client for ScaleDown PDF compression |
| `python-dotenv` | 1.0.1 | Config | Load `.env` before pydantic-settings |

### Frontend

| Technology | Details |
|-----------|---------|
| HTML5 / CSS3 / Vanilla JS | No build step, no bundler — instant load on slow connections |
| `css/styles.css` | Shared stylesheet — dark theme, responsive layout, component library |
| `js/api.js` | All backend `fetch()` calls, JWT session management, NotesAPI |
| `js/app.js` | Theme toggle, toast notifications, page animations |
| `js/layout.js` | Sidebar + navbar, reads username from localStorage |

### Storage

| Store | Technology | What's stored |
|-------|-----------|---------------|
| Relational DB | SQLite via SQLAlchemy | Users, document metadata, quiz results & scores |
| Vector DB | ChromaDB (local, HNSW) | 384-dim chunk embeddings, chunk text, metadata |
| Session | Browser localStorage | JWT token, username, user_id |

---

## 🏗 Architecture

```
┌─────────────────────────────────────────────────────────────────────┐
│                          BROWSER (Frontend)                         │
│  index · login · register · dashboard · upload · chat · test · ...  │
│              js/api.js  js/app.js  js/layout.js                     │
└────────────────────────────┬────────────────────────────────────────┘
                             │  JWT · REST · HTTP
                             ▼
┌─────────────────────────────────────────────────────────────────────┐
│                       FASTAPI (Backend)                              │
│  main.py (CORS + lifespan)                                          │
│  ├── routers/auth.py        /api/auth/register  /login              │
│  ├── routers/documents.py   /api/documents/upload  GET  DELETE      │
│  ├── routers/chat.py        /api/chat/message  (RAG pipeline)       │
│  ├── routers/tests.py       /api/tests/generate  /submit  /results  │
│  └── routers/analytics.py   /api/analytics/summary                  │
│                                                                     │
│  services/ai_service.py     FastEmbed embeddings + Gemini calls     │
│  services/file_service.py   PyMuPDF extraction + text chunking      │
└───────┬─────────────────────────┬──────────────────────────────────┘
        │                         │
        ▼                         ▼
┌───────────────┐       ┌─────────────────────────────────────────────┐
│    SQLITE     │       │              EXTERNAL SERVICES              │
│  pathshala.db │       │                                             │
│  ─────────    │       │  ┌─────────────────┐  ┌──────────────────┐ │
│  users        │       │  │  GEMINI 2.5     │  │   FASTEMBED      │ │
│  documents    │       │  │  FLASH API      │  │   ONNX (local)   │ │
│  quiz_results │       │  │  RAG answers    │  │   BAAI/bge-small │ │
└───────────────┘       │  │  Quiz MCQs      │  │   384-dim CPU    │ │
                        │  └─────────────────┘  └──────────────────┘ │
┌───────────────┐       │                                             │
│   CHROMADB    │       │  ┌─────────────────┐                       │
│  (local disk) │       │  │  SCALEDOWN API  │                       │
│  HNSW cosine  │       │  │  PDF compress   │                       │
│  384-dim vecs │       │  │  (optional)     │                       │
└───────────────┘       │  └─────────────────┘                       │
                        └─────────────────────────────────────────────┘
```

### Directory Structure

```
padhloai/
├── backend/
│   ├── main.py                  # FastAPI app, CORS, lifespan, routers
│   ├── config.py                # All settings via pydantic-settings + .env
│   ├── database.py              # SQLAlchemy engine + ChromaDB client init
│   ├── models.py                # ORM: User, Document, QuizResult
│   ├── .env                     # ← you create this (GEMINI_API_KEY etc.)
│   ├── routers/
│   │   ├── auth.py              # /api/auth/register  /api/auth/login
│   │   ├── documents.py         # /api/documents/upload  GET  DELETE
│   │   ├── chat.py              # /api/chat/message  (RAG pipeline)
│   │   ├── tests.py             # /api/tests/generate  /submit  /results
│   │   └── analytics.py         # /api/analytics/summary
│   ├── services/
│   │   ├── ai_service.py        # FastEmbed embeddings + Gemini calls
│   │   └── file_service.py      # PyMuPDF extraction + text chunking
│   └── data/
│       ├── pathshala.db         # SQLite database (auto-created)
│       └── chroma_db/           # ChromaDB vector store (auto-created)
├── frontend/
│   ├── index.html               # Landing / home
│   ├── login.html               # Auth: login
│   ├── register.html            # Auth: register
│   ├── dashboard.html           # Main student dashboard
│   ├── upload.html              # File upload UI
│   ├── chat.html                # Vidya AI chat interface
│   ├── test.html                # MCQ test-taking UI
│   ├── notes.html               # Notes / summaries
│   ├── pdfs.html                # Document library
│   ├── analytics.html           # Score history & trends
│   ├── css/
│   │   └── styles.css           # Global stylesheet
│   └── js/
│       ├── api.js               # Backend calls + JWT session + NotesAPI
│       ├── app.js               # Theme, toasts, animations
│       └── layout.js            # Sidebar + navbar
├── requirements.txt
└── README.md
```

---

## 🔄 System Flowcharts

### 1 — Document Upload & Ingestion Pipeline

```
Student selects file
        │
        ▼
┌───────────────────┐     NO    ┌──────────────┐
│  Valid type?      │──────────▶│  415 Error   │
│  PDF / TXT / MD   │           └──────────────┘
└────────┬──────────┘
         │ YES
         ▼
┌───────────────────┐     NO    ┌──────────────┐
│  Size ≤ 20 MB?    │──────────▶│  413 Error   │
└────────┬──────────┘           └──────────────┘
         │ YES
         ▼
  ② ScaleDown compress (optional, if SCALEDOWN_API_KEY set)
         │
         ▼
  ③ PyMuPDF text extraction
         │
         ▼
  ④ RecursiveCharacterTextSplitter
     chunk_size=750, chunk_overlap=100
         │
         ▼
  ⑤ FastEmbed ONNX → 384-dim vectors (CPU, local)
         │
         ├────────────────────────────────────────▶
         │                                         │
         ▼                                         ▼
  ⑥ ChromaDB.add()                        ⑦ SQLite INSERT
     HNSW cosine index                       Document metadata
     metadata: user_id, document_id,         chunk_count,
               chunk_index, filename         uploaded_at
         │
         ▼
    201 Created ✓
```

---

### 2 — RAG Chat Pipeline

```
User sends message
        │
        ▼
① FastEmbed.embed_query()
  → 384-dim vector  (CPU, free, local)
        │
        ▼
② ChromaDB.query()
  n_results=3, distance=cosine
  where={ user_id: current_user.id }   ← per-user isolation
        │
        ├── No chunks found ──▶ "Please upload documents first"
        │
        │ Chunks found
        ▼
③ build_rag_prompt()
  ┌─────────────────────────────────────────────┐
  │ System: "You are Vidya, friendly tutor..."  │
  │ [Chunk 1] ... context from your PDF ...     │
  │ [Chunk 2] ... context from your PDF ...     │
  │ [Chunk 3] ... context from your PDF ...     │
  │ Question: <user's message>                  │
  └─────────────────────────────────────────────┘
        │
        ▼
④ call_gemini()  ──── Tenacity retry (up to 5×, 4s→32s backoff) ────▶ 429 if exhausted
        │
        ▼
⑤ MessageResponse{
    answer: "...",
    sources: [ {chunk_text, document_filename, chunk_index} × 3 ]
  }
```

---

### 3 — Authentication Flow

```
REGISTER
  POST /api/auth/register
  { username, email, password }
        │
        ├─ username exists? → 400 "Username already taken"
        ├─ email exists?    → 400 "Email already registered"
        │
        ▼
  bcrypt.hash(password[:72])
        │
        ▼
  SQLite INSERT users
        │
        ▼
  201 UserOut { id, username, email }

──────────────────────────────────────────

LOGIN
  POST /api/auth/login  (OAuth2 form-data)
  { username, password }
        │
        ├─ user not found?        → 401 Unauthorized
        ├─ bcrypt.verify() fails? → 401 Unauthorized
        │
        ▼
  jwt.encode({ sub: user.id, exp: now+60min }, SECRET_KEY, HS256)
        │
        ▼
  200 TokenResponse { access_token, token_type, username, user_id }

──────────────────────────────────────────

PROTECTED ROUTE
  Authorization: Bearer <token>
        │
        ▼
  jose.jwt.decode(token, SECRET_KEY)
        ├─ expired / invalid → 401 Unauthorized
        │
        ▼
  db.query(User).filter(id == payload["sub"])
        ├─ user inactive → 401
        │
        ▼
  current_user injected into endpoint
```

---

### 4 — Quiz Generation & Submission

```
POST /api/tests/generate
  { document_id, num_questions: 5 }
        │
        ▼
  Verify document belongs to current_user
        │
        ▼
  ChromaDB.get(where={document_id: ...})
  Sort chunks by chunk_index → join full_text
        │
        ▼
  Gemini prompt:
  "Generate exactly 5 MCQs from this study material.
   Return ONLY valid JSON array. No markdown fences."
        │
        ▼
  Parse JSON → list[QuizQuestion]
        │
        ▼
  200 GenerateResponse { document_id, questions: [...] }

──────────────────────────────────────────

POST /api/tests/submit
  { document_id, answers: {0:"A", 1:"C",...}, questions: [...] }
        │
        ▼
  Grade locally (no extra Gemini call):
    correct_count = sum(answers[i] == questions[i].correct_answer)
    score = (correct_count / total) × 100
        │
        ▼
  SQLite INSERT quiz_results
  { score, total_questions, questions_json }
        │
        ▼
  200 SubmitResponse { score, correct, total, result_id }
```

---

## 🗄 Database Schema

```
┌─────────────────────────────┐
│           users             │
├─────────────────────────────┤
│ PK  id          INTEGER     │
│     username    VARCHAR(50) │  UNIQUE, indexed
│     email       VARCHAR(120)│  UNIQUE, indexed
│     hashed_pw   VARCHAR(200)│
│     created_at  DATETIME    │
│     is_active   BOOLEAN     │
└──────────────┬──────────────┘
               │ 1:N
       ┌───────┴──────────────────────────────────────┐
       │                                              │
       ▼                                              ▼
┌──────────────────────────┐        ┌──────────────────────────────┐
│        documents         │        │         quiz_results         │
├──────────────────────────┤        ├──────────────────────────────┤
│ PK  id            INT    │        │ PK  id              INT      │
│ FK  user_id       INT    │        │ FK  user_id         INT      │
│     filename      VARCHAR│        │ FK  document_id     INT      │
│     original_size INT    │        │     score           FLOAT    │
│     compressed_sz INT    │        │     total_questions INT      │
│     chunk_count   INT    │        │     taken_at        DATETIME │
│     doc_type      VARCHAR│        │     questions_json  TEXT     │
│     uploaded_at   DATETIME│       └──────────────────────────────┘
└─────────────┬────────────┘
              │ 1:N
              └──────────────────────────────────────▶ quiz_results.document_id


ChromaDB Collection: "pathshala_documents"
──────────────────────────────────────────
Each chunk stored as:
  id:        "{doc_uuid}_chunk_{i}"
  embedding: [float × 384]          ← BAAI/bge-small-en-v1.5
  document:  "chunk text content"
  metadata:  {
    user_id:     "42",
    document_id: "7",
    chunk_index: 3,
    filename:    "chapter1.pdf"
  }
```

---

## 📡 API Reference

Base URL: `http://localhost:8000`  
Interactive docs: [`/docs`](http://localhost:8000/docs) (Swagger UI) | [`/redoc`](http://localhost:8000/redoc)

All protected endpoints require: `Authorization: Bearer <token>`

---

### Auth — `/api/auth`

#### `POST /api/auth/register`
Register a new student account.

```json
// Request body
{ "username": "riya", "email": "riya@example.com", "password": "secret123" }

// Response 201
{ "id": 1, "username": "riya", "email": "riya@example.com" }
```

#### `POST /api/auth/login`
Authenticate with username + password (OAuth2 form-data).

```
// Request: multipart form-data
username=riya&password=secret123

// Response 200
{
  "access_token": "eyJhbGciOiJIUzI1NiJ9...",
  "token_type": "bearer",
  "username": "riya",
  "user_id": 1
}
```

---

### Documents — `/api/documents`

#### `POST /api/documents/upload` 🔒
Upload and ingest a file. Runs the full 7-step pipeline.

```
// Request: multipart/form-data
file: <PDF|TXT|MD up to 20MB>

// Response 201
{
  "message": "'chapter1.pdf' uploaded and indexed successfully.",
  "document": {
    "id": 7, "filename": "chapter1.pdf",
    "original_size": 524288, "compressed_size": 524288,
    "chunk_count": 42, "doc_type": "pdf"
  }
}
```

#### `GET /api/documents/` 🔒
List all documents for the authenticated user.

#### `DELETE /api/documents/{document_id}` 🔒
Delete document metadata from SQLite AND all vector chunks from ChromaDB. Returns `204 No Content`.

---

### Chat — `/api/chat`

#### `POST /api/chat/message` 🔒
Full RAG pipeline: embed → retrieve → generate.

```json
// Request
{ "message": "What is photosynthesis?", "document_id": null }
// document_id (optional): restrict search to a single file

// Response 200
{
  "answer": "Photosynthesis is the process by which plants...",
  "sources": [
    { "chunk_text": "Plants use sunlight to...", "document_filename": "bio.pdf", "chunk_index": 5 },
    { "chunk_text": "Chlorophyll absorbs...", "document_filename": "bio.pdf", "chunk_index": 6 },
    { "chunk_text": "The light reactions...", "document_filename": "bio.pdf", "chunk_index": 7 }
  ]
}
```

---

### Tests — `/api/tests`

#### `POST /api/tests/generate` 🔒
Generate MCQs from a document.

```json
// Request
{ "document_id": 7, "num_questions": 5 }

// Response 200
{
  "document_id": 7,
  "questions": [
    {
      "question": "What is the primary pigment in photosynthesis?",
      "options": { "A": "Carotene", "B": "Chlorophyll", "C": "Xanthophyll", "D": "Anthocyanin" },
      "correct_answer": "B",
      "explanation": "Chlorophyll is the main pigment that absorbs sunlight."
    }
  ]
}
```

#### `POST /api/tests/submit` 🔒
Submit answers, calculate score, persist result.

```json
// Request
{
  "document_id": 7,
  "answers": { "0": "B", "1": "A", "2": "C", "3": "D", "4": "B" },
  "questions": [ ...original questions from generate response... ]
}

// Response 200
{ "score": 80.0, "correct": 4, "total": 5, "result_id": 12 }
```

#### `GET /api/tests/results` 🔒
List all past quiz attempts, newest first.

---

### Analytics — `/api/analytics`

#### `GET /api/analytics/summary` 🔒
Returns aggregate stats: document count, quiz count, average score, score history.

---

### Health

#### `GET /health`
Liveness probe. No auth required.

```json
{ "status": "ok", "service": "PathShalaAI" }
```

---

## 🚀 Installation Guide

### Prerequisites

- Python 3.10+ (3.11 recommended)
- pip
- A modern browser (Chrome, Firefox, Edge)
- No GPU, no Docker required

---

### Step 1 — Clone the repository

```bash
git clone https://github.com/your-username/padhloai.git
cd padhloai
```

### Step 2 — Create a virtual environment

```bash
# Linux / macOS
python -m venv venv
source venv/bin/activate

# Windows (PowerShell)
python -m venv venv
venv\Scripts\Activate.ps1
```

### Step 3 — Install dependencies

```bash
pip install -r requirements.txt
```

> **Note:** First run downloads the FastEmbed ONNX model (~25 MB). Subsequent starts are instant.

### Step 4 — Get your free Gemini API Key

1. Go to **[aistudio.google.com/app/apikey](https://aistudio.google.com/app/apikey)**
2. Click **Create API key**
3. Copy the key

### Step 5 — Configure environment

```bash
cd backend

# Create .env file
cat > .env << EOF
GEMINI_API_KEY=your_key_here
SECRET_KEY=$(python -c "import secrets; print(secrets.token_hex(32))")
GEMINI_MODEL=gemini-2.5-flash-preview-04-17
EOF
```

### Step 6 — Start the backend

```bash
# From inside backend/ directory
uvicorn main:app --reload --port 8000
```

You should see:
```
INFO:     PathShalaAI starting up…
INFO:     SQLite tables ready.
INFO:     Gemini model loaded: gemini-2.5-flash-preview-04-17
INFO:     Uvicorn running on http://127.0.0.1:8000
```

API docs available at: **http://localhost:8000/docs**

### Step 7 — Serve the frontend

```bash
# Open a new terminal
cd frontend
python -m http.server 3000
```

Open **http://localhost:3000** in your browser.

> ⚠️ **Important:** Always use `http://localhost:3000`, NOT `file://`. Browsers block API calls from `file://` origins (CORS policy).

### Step 8 — Register and start learning

1. Go to `http://localhost:3000/register.html`
2. Create your account
3. Upload a textbook PDF at `/upload.html`
4. Start chatting with Vidya at `/chat.html`

---

## ⚙️ Environment Variables

All variables are read from `backend/.env`. Real environment variables always override `.env` values.

| Variable | Required | Default | Description |
|----------|----------|---------|-------------|
| `GEMINI_API_KEY` | ✅ Yes | — | Free at [aistudio.google.com](https://aistudio.google.com/app/apikey). Without this, AI returns 503. |
| `GEMINI_MODEL` | No | `gemini-2.5-flash-preview-04-17` | Swap to `gemini-1.5-pro` for higher quality at lower quota. |
| `SECRET_KEY` | ✅ Yes | `insecure-dev-secret` | JWT signing key. **Change in production!** |
| `ALGORITHM` | No | `HS256` | JWT algorithm. |
| `ACCESS_TOKEN_EXPIRE_MINUTES` | No | `60` | JWT token lifetime in minutes. |
| `DATABASE_URL` | No | `sqlite:///./data/pathshala.db` | SQLAlchemy connection string. |
| `CHROMA_DB_PATH` | No | `./data/chroma_db` | Directory for ChromaDB files. |
| `SCALEDOWN_API_KEY` | No | *(blank)* | Optional PDF compression. Leave blank to skip. |
| `SCALEDOWN_API_URL` | No | `https://api.scaledown.io/v1/compress` | ScaleDown endpoint. |

### Sample `.env`

```env
# backend/.env

# Required
GEMINI_API_KEY=AIzaSy_your_key_here
SECRET_KEY=a1b2c3d4e5f6a1b2c3d4e5f6a1b2c3d4e5f6a1b2c3d4e5f6a1b2c3d4e5f6

# Optional overrides
GEMINI_MODEL=gemini-2.5-flash-preview-04-17
ACCESS_TOKEN_EXPIRE_MINUTES=120
SCALEDOWN_API_KEY=           # leave blank to skip
```

---

## 🖥 Frontend Pages

| Page | URL | Description |
|------|-----|-------------|
| Landing | `/index.html` | Marketing page with feature overview and CTAs |
| Register | `/register.html` | Account creation form (username, email, password) |
| Login | `/login.html` | Username + password login, stores JWT in localStorage |
| Dashboard | `/dashboard.html` | Post-login home: recent docs, quick stats, navigation |
| Upload | `/upload.html` | Drag-and-drop or click-to-upload PDF/TXT/MD |
| Chat | `/chat.html` | Vidya AI chat interface with source citations panel |
| Notes | `/notes.html` | AI-generated notes and summaries |
| PDFs | `/pdfs.html` | Document library: list, filter, and delete files |
| Test | `/test.html` | Full MCQ test UI: select doc → generate → take quiz → score |
| Analytics | `/analytics.html` | Score history charts, quiz log, performance trends |

### JS Architecture

| File | Responsibility |
|------|---------------|
| `api.js` | All `fetch()` calls to backend REST API. Injects `Authorization: Bearer <token>`. Manages JWT in localStorage. NotesAPI helper. |
| `app.js` | Theme toggle (dark/light), toast notification system, page transition animations. |
| `layout.js` | Builds sidebar and top navbar dynamically. Reads username from localStorage. Handles active nav state. |

---

## 🔬 RAG Pipeline Deep Dive

### Embedding Model: BAAI/bge-small-en-v1.5

| Property | Value |
|----------|-------|
| Dimensions | 384 |
| Runtime | ONNX via FastEmbed (no PyTorch, no GPU) |
| Download size | ~25 MB (first run only) |
| Cache location | `~/.cache/fastembed/` |
| Max context | 512 tokens per chunk |
| Singleton | Loaded once via `@lru_cache(maxsize=1)` |

### Chunking Strategy

```python
# RecursiveCharacterTextSplitter settings in file_service.py
chunk_size    = 750   # ~500 words per chunk
chunk_overlap = 100   # preserves context at boundaries
separators    = ["\n\n", "\n", ". ", " ", ""]
```

### ChromaDB Collection

```python
# Configured in database.py
name     = "pathshala_documents"
distance = "cosine"              # better than L2 for text embeddings
index    = "HNSW"                # approximate nearest neighbour search

# Metadata per chunk (enables per-user isolation)
{
  "user_id":     "42",
  "document_id": "7",
  "chunk_index": 3,
  "filename":    "chapter1.pdf"
}
```

### Vidya's System Prompt

```
You are Vidya, a friendly AI tutor for students in India.
Answer using ONLY the context below. Be clear and use simple language.
If not in context say: "I couldn't find that in your uploaded materials."
```

### Gemini Retry Logic

```python
# tenacity config in ai_service.py
@retry(
    retry   = retry_if_exception_type(Exception),
    stop    = stop_after_attempt(5),
    wait    = wait_exponential(multiplier=2, min=4, max=32),
    # waits: 4s → 8s → 16s → 32s → raises HTTPException(429)
)
```

The free Gemini tier is capped at **15 RPM**. Tenacity handles bursts transparently. If all 5 retries fail, the API returns `429` with a clear message.

---

## 🔒 Security Model

### Authentication & Passwords

- **bcrypt** hashing via passlib — passwords truncated to 72 bytes before hashing (bcrypt limit)
- **JWT HS256** tokens — payload contains only `sub` (user_id) + `exp`. Validated on every protected route via FastAPI's `Depends(get_current_user)`
- Token lifetime: 60 minutes (configurable)

### Data Isolation

Every ChromaDB query applies a mandatory `where` filter:

```python
where_filter = {"user_id": str(current_user.id)}
```

Users can only retrieve their own document chunks — never another user's data.

### Upload Security

- File type allowlist: `application/pdf`, `text/plain`, `text/markdown`
- Maximum size: 20 MB
- Empty file check before processing
- No files stored on disk — only extracted text goes to ChromaDB

### Production Hardening Checklist

- [ ] Replace `allow_origins=["*"]` in CORS with your exact frontend domain
- [ ] Set a strong `SECRET_KEY` (64+ hex chars) in `.env`
- [ ] Migrate from SQLite to PostgreSQL for multi-worker deployments
- [ ] Run behind HTTPS (nginx + Let's Encrypt or Caddy)
- [ ] Use `gunicorn -w 4 -k uvicorn.workers.UvicornWorker main:app`
- [ ] Add per-user rate limiting on `/api/chat/message` to manage Gemini quota

---

## 🔧 Troubleshooting

| Symptom | Cause | Fix |
|---------|-------|-----|
| `WARNING: GEMINI_API_KEY is not set` | `.env` missing or wrong path | Run `uvicorn` from inside the `backend/` directory. Verify `backend/.env` exists. |
| `429 AI rate-limited` | Gemini free tier 15 RPM exceeded | Wait 60 seconds. App retries automatically up to 5×. |
| CORS error in browser | Frontend opened via `file://` | Serve with `python -m http.server 3000` and open `http://localhost:3000`. |
| `422: Could not extract text` | Scanned / image-only PDF | PadhloAI requires text-based PDFs. Use digital textbooks, not photograph scans. |
| `413: File exceeds 20 MB` | File too large | Compress externally (ilovepdf.com) or enable ScaleDown API in `.env`. |
| FastEmbed download hangs on startup | First run downloading ~25 MB model | Wait for `"FastEmbed ready."` in logs. Subsequent starts are instant. |
| `502: AI returned unexpected format` | Gemini added markdown fences to JSON | Try again — the app strips fences but very malformed responses fail. |
| `401 Unauthorized` on API calls | JWT expired (default 60 min) | Log in again, or increase `ACCESS_TOKEN_EXPIRE_MINUTES` in `.env`. |
| Vidya says "no documents uploaded" | No files ingested yet | Upload at least one PDF/TXT on `/upload.html` before chatting. |
| ChromaDB error on query | Collection empty for user | Upload a document first — ChromaDB raises an error when no vectors match the filter. |

---

## 🌐 Production Deployment

### Recommended Stack

```bash
# Install production server
pip install gunicorn

# Run with multiple workers
gunicorn -w 4 -k uvicorn.workers.UvicornWorker main:app \
  --bind 0.0.0.0:8000 \
  --access-logfile - \
  --error-logfile -
```

### nginx Reverse Proxy

```nginx
server {
    listen 80;
    server_name yourdomain.com;

    location /api/ {
        proxy_pass         http://127.0.0.1:8000;
        proxy_set_header   Host $host;
        proxy_set_header   X-Real-IP $remote_addr;
        proxy_set_header   X-Forwarded-For $proxy_add_x_forwarded_for;
    }

    location / {
        root   /var/www/padhloai/frontend;
        index  index.html;
    }
}
```

### Docker (Community Contributed)

```dockerfile
# Dockerfile
FROM python:3.11-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY backend/ .
EXPOSE 8000
CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"]
```

```yaml
# docker-compose.yml
version: "3.9"
services:
  backend:
    build: .
    ports:
      - "8000:8000"
    environment:
      - GEMINI_API_KEY=${GEMINI_API_KEY}
      - SECRET_KEY=${SECRET_KEY}
    volumes:
      - ./backend/data:/app/data   # persist SQLite + ChromaDB
```

### Scaling Considerations

| Component | Development | Production |
|-----------|-------------|------------|
| **Database** | SQLite (single file) | PostgreSQL (multi-worker safe) |
| **Vector Store** | ChromaDB local disk | ChromaDB HTTP server or Qdrant/Pinecone |
| **LLM** | Gemini free (15 RPM) | Gemini paid tier or add per-user rate limiting |
| **File Storage** | Not stored (text only) | S3/GCS if you want to serve PDFs back |
| **Process** | `uvicorn --reload` | `gunicorn -w 4 UvicornWorker` |

---

## 📄 License

MIT License — see [LICENSE](LICENSE) for full terms.

---

<div align="center">

**PadhloAI** — Built with ❤️ for students across India

[FastAPI](https://fastapi.tiangolo.com) · [Gemini](https://aistudio.google.com) · [ChromaDB](https://trychroma.com) · [FastEmbed](https://github.com/qdrant/fastembed)

</div>