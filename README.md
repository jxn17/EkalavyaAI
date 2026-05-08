<div align="center">

# 🚀 Ekalavya AI

### *Your AI-Powered Career Mentor & Mock Interview Platform*

[![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://python.org)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.115+-009688?style=for-the-badge&logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com)
[![React](https://img.shields.io/badge/React-19-61DAFB?style=for-the-badge&logo=react&logoColor=black)](https://react.dev)
[![LangGraph](https://img.shields.io/badge/LangGraph-Agentic_AI-FF6B35?style=for-the-badge&logo=chainlink&logoColor=white)](https://langchain-ai.github.io/langgraph/)
[![LiveKit](https://img.shields.io/badge/LiveKit-Real_Time-7C3AED?style=for-the-badge&logo=webrtc&logoColor=white)](https://livekit.io)
[![Supabase](https://img.shields.io/badge/Supabase-Database-3FCF8E?style=for-the-badge&logo=supabase&logoColor=white)](https://supabase.com)

<br/>

**Ekalavya AI** is a full-stack, AI-native career mentorship platform that combines a **LangGraph-powered conversational agent**, a **real-time voice & video mock interviewer with avatar**, and an **advanced ATS resume scorer** — built to help students and early-career professionals navigate the tech job market.

<br/>

[Features](#-features) · [Architecture](#-architecture) · [Tech Stack](#-tech-stack) · [Getting Started](#-getting-started) · [Project Structure](#-project-structure) · [API Reference](#-api-reference) · [License](#-license)

</div>

---

## ✨ Features

### 🧠 AI Career Mentor — *"Lakshya"*
- **Multi-turn conversational agent** built on **LangGraph** with stateful graph traversal (Decision → Tool → Response)
- **RAG-powered resume analysis** using FAISS vector store with OpenAI embeddings for context-aware advice
- **Live GitHub & LeetCode profiling** — fetches and analyzes real-time data from public APIs (repos, commits, problem-solving stats, contest ratings)
- **Cross-data intelligence** — correlates resume claims against GitHub activity and LeetCode performance to identify gaps and hidden strengths
- **Emotionally-aware routing** — detects emotional, greeting, farewell, and off-topic queries with distinct response strategies
- **Role & company targeting** — tailored advice for specific positions (e.g., "Am I ready for Razorpay SDE-1?")

### 🎙️ Real-Time Voice Mock Interviews
- **LiveKit WebRTC** voice pipeline with sub-second latency
- **Simli AI Avatar** — photorealistic animated interviewer face for immersive experience
- **Deepgram Nova-3 STT** — multilingual speech-to-text with high accuracy
- **Cartesia Sonic-3 TTS** — natural, expressive text-to-speech output
- **Silero VAD** — voice activity detection for intelligent turn-taking
- **Structured 5-question interview flow** powered by a dedicated LangGraph state machine with tool-calling (RAG + answer recording)
- **Live transcript relay** — real-time data messages published to the room for frontend display
- **Role-adaptive questions** — interview questions dynamically tailored to the selected job role

### 📊 Advanced ATS Resume Scorer
- **Multi-dimensional scoring** (Skill Match · Experience Quality · Project Quality · Resume Structure · Job Relevance)
- **Semantic skill matching** with synonym resolution (e.g., "k8s" → "kubernetes", "ML" → "machine learning")
- **Role-weighted skill importance** — different scoring profiles for Backend, Frontend, Data Science, DevOps, and Data Engineering roles
- **TF-IDF cosine similarity** for job description relevance scoring
- **Quantification detection** — identifies and rewards measurable impact in bullet points
- **Actionable gap analysis** with prioritized recommendations

### 🌐 Modern Frontend Portal
- **React 19 + Vite** SPA with **Tailwind CSS** and **Framer Motion** animations
- **7 purpose-built pages**: Login, Home, AI Dashboard, Orbit Explorer, Role Forum, Company Forum, Mock Interview
- **Real-time chat interface** with markdown rendering and conversation history
- **Resume upload with instant ATS feedback** — visual score breakdown with radar-style component display
- **Resume Roadmap Generator** — AI-synthesized resume content blocks from GitHub + LeetCode data
- **LiveKit room integration** — in-browser WebRTC audio session with live transcript overlay

---

## 🏗 Architecture

```
┌─────────────────────────────────────────────────────────────────────┐
│                        FRONTEND (React + Vite)                      │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌───────────┐ │
│  │  Login   │ │   Home   │ │    AI    │ │  Orbit   │ │   Mock    │ │
│  │  Page    │ │   Page   │ │Dashboard │ │ Explorer │ │ Interview │ │
│  └────┬─────┘ └────┬─────┘ └────┬─────┘ └────┬─────┘ └─────┬─────┘ │
│       └─────────────┴────────────┴────────────┴─────────────┘       │
│                              │  REST API  │  WebRTC (LiveKit)       │
└──────────────────────────────┼────────────┼─────────────────────────┘
                               │            │
┌──────────────────────────────┼────────────┼─────────────────────────┐
│                    BACKEND SERVICES                                  │
│                              │            │                          │
│  ┌───────────────────────────▼──┐  ┌──────▼──────────────────────┐  │
│  │   FastAPI Application        │  │  LiveKit Agent Server       │  │
│  │                              │  │  (Port 8082)                │  │
│  │  ┌────────────────────────┐  │  │  ┌──────────────────────┐   │  │
│  │  │  LangGraph: Lakshya   │  │  │  │  LangGraph: Alex     │   │  │
│  │  │  ┌──────┐ ┌─────┐     │  │  │  │  ┌────────┐          │   │  │
│  │  │  │Decide│→│Tools│→Resp │  │  │  │  │call_llm│⇄tool_exec│   │  │
│  │  │  └──────┘ └─────┘     │  │  │  │  └────────┘          │   │  │
│  │  └────────────────────────┘  │  │  └──────────────────────┘   │  │
│  │                              │  │                              │  │
│  │  ┌──────────┐ ┌───────────┐  │  │  ┌────────┐ ┌───────────┐  │  │
│  │  │ ATS      │ │ Resume    │  │  │  │Deepgram│ │  Cartesia  │  │  │
│  │  │ Scorer   │ │ Roadmap   │  │  │  │  STT   │ │   TTS      │  │  │
│  │  └──────────┘ └───────────┘  │  │  └────────┘ └───────────┘  │  │
│  └──────────────────────────────┘  │  ┌────────┐ ┌───────────┐  │  │
│                                    │  │ Silero │ │   Simli    │  │  │
│                                    │  │  VAD   │ │  Avatar    │  │  │
│                                    │  └────────┘ └───────────┘  │  │
│                                    └─────────────────────────────┘  │
└─────────────────────┬───────────────────────────────────────────────┘
                      │
┌─────────────────────▼───────────────────────────────────────────────┐
│                      DATA & EXTERNAL APIS                            │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────────────────┐ │
│  │ Supabase │  │  GitHub   │  │ LeetCode │  │  OpenRouter / Sarvam │ │
│  │ (DB +    │  │   REST    │  │ GraphQL  │  │    LLM APIs          │ │
│  │ Storage) │  │   API     │  │   API    │  │                      │ │
│  └──────────┘  └──────────┘  └──────────┘  └──────────────────────┘ │
└─────────────────────────────────────────────────────────────────────┘
```

### LangGraph Agent Flows

**Career Mentor (Lakshya)** — `backend/graph.py`
```
START → decision_node ──┬──→ tool_node → response_node → END
                        │        ↑
                        │   [resume_tool, github_tool, leetcode_tool]
                        │
                        └──→ response_node → END
                             (greetings, emotional, off-topic, farewell)
```

**Mock Interviewer (Alex)** — `interview_agent/graph.py`
```
START → call_llm ──┬──→ tool_executor → call_llm  (loop)
                   │        ↑
                   │   [company_info_tool, record_answer_tool]
                   │
                   └──→ END  (no tool calls → final response)
```

---

## 🛠 Tech Stack

| Layer | Technology | Purpose |
|-------|-----------|---------|
| **Frontend** | React 19, Vite 8, Tailwind CSS | SPA with modern component architecture |
| **Animations** | Framer Motion | Page transitions & micro-interactions |
| **Chat UI** | React Markdown, Remark GFM | Rich markdown rendering for AI responses |
| **Voice/Video** | LiveKit Client SDK, WebRTC | Real-time audio/video interview sessions |
| **Backend API** | FastAPI, Uvicorn (ASGI) | High-performance async REST API |
| **AI Orchestration** | LangGraph, LangChain | Stateful multi-agent graph workflows |
| **LLM** | OpenRouter (GPT), Sarvam AI | Chat completions with tool calling |
| **Embeddings** | OpenAI / Sarvam Embeddings | Vector embeddings for RAG retrieval |
| **Vector Store** | FAISS (mentor), ChromaDB (interviewer) | Similarity search over resume/company docs |
| **Speech** | Deepgram Nova-3 (STT), Cartesia Sonic-3 (TTS) | Real-time speech processing |
| **Avatar** | Simli AI | Photorealistic animated interviewer face |
| **VAD** | Silero VAD | Voice activity detection for turn-taking |
| **Database** | Supabase (PostgreSQL + Storage) | User data, resume storage, role/company data |
| **ATS Scoring** | scikit-learn (TF-IDF + Cosine Similarity) | Resume-JD relevance analysis |
| **PDF Processing** | PyPDF, LangChain Loaders | Resume text extraction |

---

## 🚀 Getting Started

### Prerequisites

- **Python 3.10+** and **Node.js 18+**
- **Supabase** project (free tier works)
- API keys for: OpenRouter (or any OpenAI-compatible LLM), Sarvam AI, Deepgram, Cartesia, Simli, LiveKit

### 1. Clone the Repository

```bash
git clone https://github.com/Rissk9/EkalavyaAI.git
cd EkalavyaAI
```

### 2. Backend Setup

```bash
# Create and activate virtual environment
python -m venv venv
# Windows
venv\Scripts\activate
# Linux/Mac
source venv/bin/activate

# Install dependencies
pip install -r requirements.txt
```

### 3. Configure Environment

```bash
cp .env.example .env
# Edit .env with your API keys (see .env.example for all variables)
```

### 4. Set Up Database

Run the SQL in `setup_database.sql` against your Supabase project to create the `app_config` table. Also create a private storage bucket named `resumes`.

### 5. Start the Backend

```bash
uvicorn backend.main:app --reload --port 8000
```

### 6. Frontend Setup

```bash
cd frontend
npm install
npm run dev
```

### 7. Start the Interview Agent (Optional)

```bash
cd interview_agent
pip install -r requirements.txt
# Configure interview_agent/.env with LiveKit, Sarvam, Deepgram, Cartesia, Simli keys
python agent.py
```

---

## 📁 Project Structure

```
EkalavyaAI/
├── backend/                    # FastAPI backend
│   ├── main.py                 # App entry point, routes, lifespan
│   ├── graph.py                # LangGraph StateGraph (Decision → Tools → Response)
│   ├── nodes.py                # Graph nodes: decision routing, tool execution, LLM response
│   ├── tools.py                # LangChain tools: resume RAG, GitHub API, LeetCode GraphQL
│   ├── state.py                # AgentState TypedDict
│   ├── config.py               # Pydantic settings from .env
│   ├── database.py             # Supabase operations (CRUD, storage, PDF extraction)
│   ├── dependencies.py         # Shared singletons (LLM, embeddings, vectorstore)
│   ├── interview.py            # LiveKit token signing + interview save endpoints
│   └── advancedats.py          # Advanced ATS scorer (1200+ lines of scoring logic)
│
├── interview_agent/            # LiveKit voice/video agent (runs as separate process)
│   ├── agent.py                # LiveKit AgentServer, Simli avatar, session lifecycle
│   ├── graph.py                # LangGraph for structured interviews (LLM ⇄ tool loop)
│   ├── requirements.txt        # Agent-specific dependencies
│   └── TechCompanyInfo.pdf     # RAG source for company_info_tool
│
├── frontend/                   # React 19 + Vite SPA
│   └── src/
│       ├── pages/
│       │   ├── LoginPage.jsx           # Authentication
│       │   ├── HomePage.jsx            # Landing / navigation hub
│       │   ├── AiDashboardPage.jsx     # Chat + resume upload + ATS scoring
│       │   ├── OrbitPage.jsx           # Role exploration (orbit visualization)
│       │   ├── RoleForumPage.jsx       # Role-specific community/info
│       │   ├── CompanyForumPage.jsx    # Company-specific community/info
│       │   └── MockInterviewPage.jsx   # LiveKit WebRTC interview room
│       └── components/
│           ├── Navbar.jsx              # Persistent navigation
│           └── ResumeHelperModal.jsx   # Resume roadmap generator modal
│
├── setup_database.sql          # Supabase schema (app_config table)
├── requirements.txt            # Backend Python dependencies
├── asgi.py                     # ASGI entry point for deployment
├── .env.example                # Environment variable template
└── README.md
```

---

## 📡 API Reference

### Career Mentor

| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/chat` | Multi-turn conversation with Lakshya (supports role/company targeting) |
| `POST` | `/upload-resume` | Upload resume PDF → extract text → ATS score → reload RAG |
| `DELETE` | `/resume` | Delete stored resume |
| `POST` | `/resume/generate-roadmap` | Generate resume content from GitHub + LeetCode data |
| `POST` | `/update-usernames` | Save GitHub/LeetCode usernames |
| `GET` | `/user-data` | Retrieve stored user profile |
| `GET` | `/roles` | List all available roles |
| `GET` | `/orbit-data/{id}` | Get role details + company data for orbit view |

### Mock Interview

| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/api/interview/token` | Sign a LiveKit JWT with job role metadata |
| `POST` | `/api/interview/save` | Persist interview answers to disk |

---

## 🧩 Key Design Decisions

1. **Two separate LangGraph agents** — The career mentor ("Lakshya") and mock interviewer ("Alex") run as independent graph workflows with distinct state schemas, tools, and routing logic. This separation allows each agent to evolve independently.

2. **Keyword-based decision routing over LLM classification** — The decision node uses hand-tuned keyword matching for intent classification. This is a deliberate choice: it's faster (0ms vs ~500ms LLM call), deterministic, and avoids burning tokens on every message just for routing.

3. **Dual vector store strategy** — FAISS for the career mentor (lightweight, in-process) and ChromaDB for the interview agent (persistent, supports re-indexing). Each is optimized for its use case.

4. **LiveKit over WebSocket for interviews** — WebRTC provides sub-200ms audio latency essential for natural conversation flow. The agent runs as a separate server process, enabling horizontal scaling independent of the API server.

5. **Sarvam AI for interview LLM** — Supports tool calling with an OpenAI-compatible API, enabling the same LangChain/LangGraph patterns used throughout the project. Custom `SarvamChatModel` wrapper handles serialization nuances.

---

## 📄 License

This project is open source. Feel free to fork, modify, and use for your own learning and projects.

---

<div align="center">

**Built with ❤️ by [Rissk9](https://github.com/Rissk9)**

*"The greatest teacher you'll ever have is the one who believed in you before you believed in yourself."*

</div>
