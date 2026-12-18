# Codivo

**An AI mock interviewer for DSA problems, built as a Chrome extension for LeetCode.**

Open any LeetCode problem, click the extension, and Codivo plays a strict FAANG-style interviewer: it introduces the problem, makes you restate it, evaluates your approach, and guides you through coding with hints — without ever handing you the solution. You can answer by typing or by speaking.

---

## Features

- **One-click problem import** — reads the open LeetCode problem through LeetCode's GraphQL API and splits it into description, examples and constraints.
- **Staged interview flow** — three specialised agents, orchestrated with LangGraph, mirror a real interview:
  1. **Problem intro**: explains the problem, asks you to restate it, probes edge cases.
  2. **Approach evaluation**: scores your approach (1–10), lists strengths and gaps, asks a follow-up.
  3. **Coding guide**: progressive hints (conceptual → directional → specific), asks for time/space complexity, never writes the code.
- **Voice input** — record your answer; it is transcribed with Whisper (`whisper-large-v3` on Groq).
- **Voice output** — interviewer replies are read aloud with the browser's speech synthesis, with play / pause / replay per message.
- **Prompt-injection protection** — known manipulation phrases ("ignore previous instructions", "give me 10/10", …) are blocked, and all candidate input is wrapped as untrusted before it reaches the LLM.
- **Auth endpoints** — signup and login backed by Supabase Auth.

## Architecture

```
┌──────────────────────────┐        ┌────────────────────────────┐
│  Chrome Extension        │  HTTP  │  FastAPI backend           │
│  (React + Vite popup)    │ ─────► │                            │
│                          │        │  /start-interview, /chat ──┼──► LangGraph agents ──► Groq (Llama 3.1 8B)
│  content.js ─► LeetCode  │        │  /transcribe ──────────────┼──► Groq Whisper
│  GraphQL API             │        │  /signup, /login ──────────┼──► Supabase Auth
└──────────────────────────┘        └────────────────────────────┘
```

### Agent workflow

The interview is a LangGraph `StateGraph` whose state holds the message history, the current stage and the candidate's code. Each request enters the graph at the agent for the current stage:

| Stage | Agent | Moves on when the candidate… |
|---|---|---|
| `problem_intro` | `ProblemDefinitionAgent` | talks about their approach / says they're ready |
| `evaluating_thought` | `ThoughtEvaluatorAgent` | says they're ready to code |
| `coding` | `CodingGuideAgent` | — |

## Tech stack

| Layer | Tools |
|---|---|
| Extension / UI | React 19, Vite, Chrome Extensions Manifest V3, Web Speech API, MediaRecorder |
| Backend | Python, FastAPI, Uvicorn, Pydantic |
| AI | LangGraph, LangChain, Groq (`llama-3.1-8b-instant`, `whisper-large-v3`) |
| Auth | Supabase |

## Project structure

```
Codivo/
├── backend/
│   ├── main.py            # FastAPI app: auth, interview, chat, transcription, injection guard
│   ├── database.py        # Supabase client
│   ├── models.py          # Pydantic request models
│   ├── requirements.txt
│   └── agents/
│       ├── state.py       # InterviewState definition
│       ├── base.py        # Abstract base node
│       ├── nodes.py       # The three interview agents and their prompts
│       └── workflow.py    # LangGraph graph and stage routing
└── frontend/
    ├── public/
    │   ├── manifest.json  # Chrome extension manifest
    │   ├── content.js     # Reads the LeetCode problem
    │   └── options.*      # Microphone permission page
    └── src/
        ├── App.jsx        # Interview chat UI with voice in/out
        └── services/api.js
```

## Getting started

### Prerequisites

- Python 3.10+
- Node.js 18+
- A [Groq](https://console.groq.com) API key
- A [Supabase](https://supabase.com) project (only needed for signup/login)

### 1. Backend

```bash
cd backend
python -m venv venv
venv\Scripts\activate          # macOS/Linux: source venv/bin/activate
pip install -r requirements.txt
```

Create `backend/.env`:

```env
GROQ_API_KEY=your_groq_api_key
SUPABASE_URL=your_supabase_project_url
SUPABASE_KEY=your_supabase_anon_key
```

Run the server (it listens on `http://127.0.0.1:8000`):

```bash
python main.py
```

### 2. Extension

```bash
cd frontend
npm install
npm run build
```

Then in Chrome:

1. Go to `chrome://extensions` and turn on **Developer mode**.
2. Click **Load unpacked** and select the `frontend/dist` folder.

### 3. Use it

1. Open any problem on `leetcode.com/problems/...`.
2. Click the Codivo extension icon, then **Scan Problem & Start**.
3. Answer by typing, or click the mic to speak. The first time, a setup page opens to grant microphone access.

## API

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/` | Health check |
| `POST` | `/signup` | Create a user (`email`, `password`) |
| `POST` | `/login` | Log in, returns an access token |
| `POST` | `/start-interview` | Start an interview from problem data (`title`, `description`, `examples`, `constraints`) |
| `POST` | `/chat` | Send a candidate message (`user_message`, `session_id` query params) |
| `POST` | `/transcribe` | Transcribe an audio file (multipart `file`) |

## Roadmap

- Per-user sessions persisted in Supabase (sessions are currently in-memory with a single session ID)
- Protect interview endpoints with the login token
- LLM-based stage classification instead of keyword routing
- Send the candidate's code from the LeetCode editor to the coding agent
- End-of-interview report with an overall score
