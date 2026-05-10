# LegalVision

**Monorepo for an AI-assisted legal research and document-analysis application.**  
The stack pairs a **React / TypeScript** single-page client with a **FastAPI** service that orchestrates a tool-using legal agent, persistent chat in **MongoDB**, and multimodal ingestion (documents and images).

| Surface | Role |
|--------|------|
| [`frontend/`](frontend/) | Vite + React 18 UI, Redux Toolkit API layer, Tailwind CSS |
| [`backend/`](backend/) | REST API, JWT auth, AIML-hosted LLM, web search + vector retrieval |

**Live demo:** [legal-vision-app-for-law-flame.vercel.app](https://legal-vision-app-for-law-flame.vercel.app/)  

This repository consolidates development that previously lived in separate frontend and backend repositories (history preserved upstream).

---

## Table of contents

1. [Disclaimer](#disclaimer)  
2. [System overview](#system-overview)  
3. [Architecture](#architecture)  
4. [Repository layout](#repository-layout)  
5. [Prerequisites](#prerequisites)  
6. [Configuration](#configuration)  
7. [Local development](#local-development)  
8. [HTTP API](#http-api)  
9. [Agent behavior and limits](#agent-behavior-and-limits)  
10. [Operations and security notes](#operations-and-security-notes)  
11. [Testing](#testing)  
12. [Deployment](#deployment)  
13. [Contributing](#contributing)  
14. [License and lineage](#license-and-lineage)  

---

## Disclaimer

LegalVision is **software for information and workflow support**, not a law firm and **not a substitute for qualified legal counsel**. Model output can be incomplete, outdated, or wrong for your jurisdiction. Users remain responsible for verifying facts, applying law correctly, and obtaining professional advice where appropriate.

---

## System overview

- **Authenticated chat:** Users register and log in; the API issues JWTs. Chats and messages are stored per user in MongoDB.  
- **Multimodal `POST /chat`:** Optional PDF, DOCX, or TXT documents and optional images are extracted to text (including OCR for images where configured). Combined user text + extracted content is capped at **500 words** before the request is rejected.  
- **Agent:** A `LegalAIAgent` drives the conversation via an OpenAI-compatible client pointed at **AIML API**. It may call tools for **recent-law web search** and **country-scoped vector context** over MongoDB, within a bounded iteration budget.  
- **Observability of tool use:** `GET /chat/actions/stream` exposes agent actions as **Server-Sent Events** for UI or debugging.

Authoritative contract for request/response shapes is the running service: **`GET /docs`** (OpenAPI / Swagger UI) when the backend is up.

---

## Architecture

```mermaid
flowchart LR
  subgraph client [Frontend]
    UI[React SPA]
    RTK[Redux Toolkit APIs]
  end
  subgraph api [Backend FastAPI]
    AUTH[JWT auth]
    CHAT[POST /chat]
    AGENT[LegalAIAgent]
  end
  subgraph data [Data and tools]
    MDB[(MongoDB)]
    AIML[AIML API LLM]
    SEARCH[Search API]
  end
  UI --> RTK
  RTK -->|HTTPS + Bearer| AUTH
  RTK --> CHAT
  CHAT --> AGENT
  AGENT --> AIML
  AGENT --> SEARCH
  AGENT --> MDB
  CHAT --> MDB
  AUTH --> MDB
```

---

## Repository layout

```
/workspace
├── frontend/                 # Vite + React application
│   ├── src/
│   │   ├── components/     # UI: chat, auth, landing, etc.
│   │   ├── hooks/          # useAuth, useChat, …
│   │   └── redux/          # store + RTK Query API slices
│   ├── package.json
│   └── vite.config.ts
├── backend/                  # FastAPI service
│   ├── main.py               # App entry, routes, auth, persistence
│   ├── LegalAIAgent.py       # Tool orchestration and model calls
│   ├── WebSearchAgent.py     # Recent-law search integration
│   ├── VectorStore.py        # Mongo-backed vector / context search
│   ├── system_prompts.py     # System prompt definitions
│   ├── services/
│   │   ├── Client.py         # AIML OpenAI-compatible client
│   │   ├── document_processor.py
│   │   └── image_processor.py
│   └── requirements.txt
└── README.md
```

---

## Prerequisites

| Component | Version / notes |
|-----------|------------------|
| Node.js | **18+** (matches Vite 5 toolchain) |
| Python | **3.9+** |
| MongoDB | Atlas or self-hosted URI for app data + vector features |
| Tesseract | Required on the server host for OCR paths in image processing (`tesseract` on PATH) |

Third-party accounts: **AIML API** (LLM), **search provider** key as used by `WebSearchAgent`, and a **MongoDB** deployment.

---

## Configuration

### Backend environment variables

| Variable | Required | Purpose |
|----------|----------|---------|
| `AIML_API_KEY` | Yes (for agent) | API key for AIML’s OpenAI-compatible base URL (`services/Client.py`). |
| `SEARCH_API_KEY` | Yes (for agent startup) | Passed into `LegalAIAgent` / web search tooling. |
| `MONGODB_URI` | Yes (for agent + app) | Database for users, chats, messages, and vector store usage. |
| `JWT_SECRET_KEY` | Strongly recommended | Secret for signing access tokens (default in code is development-only). |
| `JWT_ALGORITHM` | No | Default `HS256`. |
| `JWT_EXPIRES_MINUTES` | No | Default one week if unset. |

Create a `.env` file in `backend/` (or export variables in your process manager) before starting Uvicorn. The agent **fails closed** if `SEARCH_API_KEY` or `MONGODB_URI` is missing at import time; `health` will report `agent_ready: false` in that case.

### Frontend API base URL

The client resolves the backend base URL from `frontend/src/constants/enviroments.js`. For local development, point this at `http://localhost:8000` (or your tunnel URL). Prefer wiring `import.meta.env.VITE_*` variables and rebuilding for environment-specific deployments instead of committing production URLs.

---

## Local development

### Backend

```bash
cd backend
python -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt

# Install Tesseract (example: Debian/Ubuntu)
# sudo apt-get update && sudo apt-get install -y tesseract-ocr

# Configure environment (see table above)
export AIML_API_KEY=...
export SEARCH_API_KEY=...
export MONGODB_URI=...
export JWT_SECRET_KEY=...

python main.py
```

Service listens on **`http://0.0.0.0:8000`**. Interactive docs: **`http://localhost:8000/docs`**.

### Frontend

```bash
cd frontend
npm install
npm run dev
```

Default Vite dev server: **`http://localhost:5173`**.

---

## HTTP API

All authenticated routes expect:

```http
Authorization: Bearer <access_token>
```

Unless noted, payloads are JSON with `Content-Type: application/json`.

### Auth

| Method | Path | Body | Notes |
|--------|------|------|-------|
| `POST` | `/register` | `{ "name", "email", "password" }` | Creates user; returns JWT + user summary. |
| `POST` | `/login` | `{ "email", "password" }` | Returns JWT + user summary. |

### Chat and history

| Method | Path | Description |
|--------|------|-------------|
| `POST` | `/chat` | **Multipart form:** `message` (required), optional `document`, optional `image`, optional `context`, optional `chat_id` to continue a thread. Requires `Authorization`. |
| `GET` | `/chat/actions/stream` | **SSE** stream of recent agent actions (polling interval on server ~1s). |
| `POST` | `/chat/clear` | Clears in-memory agent conversation state (not a full DB wipe). |
| `GET` | `/history` | Lists chat summaries for the authenticated user. |
| `GET` | `/history/{chat_id}` | Returns a single chat with ordered messages. |

### Health

| Method | Path | Response semantics |
|--------|------|--------------------|
| `GET` | `/health` | `{ "status", "agent_ready" }` — use `agent_ready` to confirm the legal agent initialized. |

### Example: authenticated multipart chat

```bash
TOKEN="<jwt>"

curl -sS -X POST "http://localhost:8000/chat" \
  -H "Authorization: Bearer ${TOKEN}" \
  -F "message=Summarize the obligations in this excerpt." \
  -F "document=@./sample.pdf"
```

---

## Agent behavior and limits

- **Models:** Primary model is configured in `LegalAIAgent.py` (e.g. `gpt-5-2025-08-07`) with a documented fallback to `gpt-4o-mini` in the agent code path.  
- **Tooling:** Registered tools include recent-law search and country-scoped context retrieval; the model chooses whether to invoke them within `MAX_ITERATIONS`.  
- **Context window on uploads:** Total word count from document text, image-derived text, and optional `context` must not exceed **500** words or the API returns **400**.  
- **Conversation memory:** The agent keeps a short deque of prior turns for continuity; long-term storage is the responsibility of the chat/message collections written in `POST /chat`.

---

## Operations and security notes

- **CORS** is currently permissive (`allow_origins=["*"]`) in `main.py` — tighten to known frontend origins before production.  
- **Secrets:** Never commit `.env` files or live API keys; rotate keys if exposed.  
- **JWT:** Use a long, random `JWT_SECRET_KEY` in every non-local environment.  
- **Dependency and image surface:** Keep Python and system packages patched; OCR and document parsers increase attack surface for malicious files — restrict uploads and consider antivirus / sandboxing for untrusted deployments.

---

## Testing

```bash
# Backend (from backend/)
python -m pytest

# Frontend (from frontend/)
npm run lint
# Add project-specific unit tests when present
```

---

## Deployment

- **Frontend:** `npm run build` produces static assets suitable for Vercel or any static host; see `frontend/vercel.json` and `frontend/VERCEL_DEPLOYMENT.md` if present.  
- **Backend:** Uvicorn-compatible ASGI app (`main:app`); `Procfile` is provided for Heroku-style hosts. Set production environment variables in the platform dashboard.  
- **Data:** Use a managed MongoDB tier with backups and network allowlisting appropriate to your API host.

---

## Contributing

1. Fork or branch from `main`.  
2. Keep changes focused; match existing style and lint rules.  
3. Run backend tests and frontend lint before opening a pull request.  
4. Use clear commit messages and describe user-visible behavior in the PR body.

---

## License and lineage

- License: see [frontend/LICENSE](frontend/LICENSE); add a root-level license file if you standardize on one policy for the whole monorepo.  
- **Prior repositories:** [Legal-Vision-app-for-law (frontend)](https://github.com/abdullahxyz85/Legal-Vision-app-for-law.git) · [LegalVision-backend](https://github.com/MUHAMMAD-AZEEM-AZAM/LegalVision-backend.git)

---

*Documentation reflects the repository layout as of the last update to this file. For behavioral truth, prefer the source under `frontend/` and `backend/` and the generated OpenAPI schema from a running API instance.*
