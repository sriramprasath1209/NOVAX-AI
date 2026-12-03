<div align="center">
  <img src="src/assets/logo.svg" alt="NOVAX-AI Logo" width="140" />

  # NOVAX-AI

  **Privacy-First Personal AI Assistant & Multi-User Workspace**

  [![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?style=flat-square&logo=python&logoColor=white)](https://www.python.org/)
  [![LLM](https://img.shields.io/badge/LLM-Ollama%20%28gemma3%29-000000?style=flat-square)](https://ollama.com/)
  [![Database](https://img.shields.io/badge/Database-SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)](https://www.sqlite.org/)
  [![Interface](https://img.shields.io/badge/Interface-Web%20UI%20%7C%20CLI%20%7C%20WSGI-6366F1?style=flat-square)](#running-the-application)
  [![License](https://img.shields.io/badge/License-MIT-22C55E?style=flat-square)](#license)
</div>

---

## Table of Contents

- [Project Overview](#project-overview)
- [Key Features](#key-features)
- [System Architecture](#system-architecture)
- [Technology Stack](#technology-stack)
- [Project Directory Structure](#project-directory-structure)
- [Installation and Setup](#installation-and-setup)
- [Environment Configuration](#environment-configuration)
- [Running the Application](#running-the-application)
- [Application Workflow](#application-workflow)
- [API Documentation](#api-documentation)
- [Database Design](#database-design)
- [Screenshots and Visual Assets](#screenshots-and-visual-assets)
- [Usage Instructions](#usage-instructions)
- [Security Considerations](#security-considerations)
- [Future Enhancements](#future-enhancements)
- [Contribution Guidelines](#contribution-guidelines)
- [License](#license)
- [Author and Maintainer](#author-and-maintainer)

---

## Project Overview

**NOVAX-AI** is a self-hosted, privacy-first personal AI assistant engineered in Python with local LLM execution via [Ollama](https://ollama.com/) (`gemma3`), strict multi-user workspace isolation backed by SQLite, deterministic natural-language intent routing, document parsing, live information retrieval, and macOS desktop automation.

Unlike stateless chat wrappers, NOVAX-AI combines a threaded HTTP/WSGI server and single-page dark-mode web workspace with an extensible intent-processing pipeline (`Brain` and `IntentManager`). Every authenticated user operates inside an isolated workspace (`user_id`-scoped tables) containing persistent conversations, a 9-category Personal Memory Center, project outlines, a tagged task checklist, and customizable AI response settings. When an Ollama runtime is unavailable, the assistant degrades gracefully with an informative offline fallback response while keeping memory, tasks, projects, and system intents operational.

---

## Key Features

### Core Capabilities
- **Dual Runtime Modes & WSGI Support**: Run locally as a multi-threaded HTTP web workspace (`python3 main.py web`), an interactive terminal assistant (`python3 main.py`), or via any WSGI-compatible server (`main:app` / `src.web_app.wsgi_app`).
- **Local LLM Execution with Graceful Fallback**: Integrates with `ollama.chat(model="gemma3", ...)` and injects live IST timestamp context, user memory context, active response style, and optional live search/document context. Automatically returns an offline status fallback if `ollama` is not installed or unreachable.
- **Multi-User Authentication & Strict Data Isolation**: Enforces `user_id` isolation across `memories`, `conversations`, `messages`, `projects`, `tasks`, and `settings` using PBKDF2-HMAC-SHA256 password hashing and token-based sessions (`session_id` `HttpOnly` cookies or `Bearer` headers).

### Personal Memory Center
- **9 Structured Memory Categories**: Organizes personalization across `Profile`, `Education`, `Career & Skills`, `Interests`, `Goals`, `Response Preferences`, `Projects`, `Routines`, and `Custom Memories`.
- **Source Provenance & Search**: Tracks memory metadata (`source`, `created_at`, `updated_at`) and supports real-time keyword search via `/api/memory/search`.
- **Natural-Language & Inline UI Control**: Supports inline field editing, chip management (skills, subjects, interests), clear-all safeguards, and conversational commands (`Remember my name is ...`, `Forget that ...`, `Show me what you remember`).

### Intent Engine & Productivity Workspace
- **Deterministic Intent Priority Pipeline**: Routes actionable queries through six ordered handlers before invoking the LLM:
  1. `SystemAutomationIntent` (macOS alarms, countdown timers, native app launching, system volume/mute control)
  2. `BriefingIntent` (executive daily briefing combining pending tasks, active projects, and live headlines)
  3. `TaskIntent` (create, list, filter, and complete checklist items with tags)
  4. `ProjectIntent` (create and list workspace projects with descriptions)
  5. `MemoryIntent` (explicit memory storage, retrieval, selective deletion, and reset)
  6. `WeatherIntent` (live weather via `wttr.in` with memory-based and history-based location resolution)
- **Document Attachment & Analysis**: Parses uploaded `.pdf` (via optional `PyMuPDF`), `.docx`/`.doc` (via `zipfile` + XML extraction), source code, JSON, CSV, and Markdown files up to a 60,000-character context budget (`src/file_parser.py`).
- **Live Web Enrichment**: When enabled per user (`web_search`), augments queries with live headlines from Google News RSS and factual summaries from the Wikipedia API (`src/search_engine.py`).
- **Tabular Formatting Enforcement**: Automatically detects tabular requests and performs a post-processing conversion pass if the model output is not formatted as a fenced Markdown table.
- **Configurable Web Workspace**: Includes dark-mode color themes (`Dark`, `Midnight Navy`, `OLED Pure Black`), font scaling (`Normal`, `Large`), response modes (`Default`, `Concise`, `Code-First`, `In-Depth`), and backend workspace data export and reset APIs (`/api/settings/export`, `/api/settings/clear_data`).

---

## System Architecture

NOVAX-AI follows a modular layered architecture separating transport, authentication, cognitive orchestration, domain intents, external integrations, and SQLite persistence.

```mermaid
flowchart TB
    subgraph Client["Client Layer"]
        WebUI["Web Workspace SPA (HTML/CSS/JS)"]
        CLI["Terminal CLI (src/chat.py)"]
    end

    subgraph Transport["Server & Entry Layer"]
        Main["main.py (CLI / Web / WSGI Export)"]
        HTTP["NOVAXServer & NOVAXRequestHandler"]
        WSGI["wsgi_app (WSGI Adapter)"]
        Auth["Auth Module (src/auth.py)"]
    end

    subgraph Core["Cognitive & Orchestration Layer"]
        Brain["Brain (src/brain.py)"]
        IntentMgr["IntentManager (src/intent.py)"]
        ConvMgr["Conversation Manager (src/conversation.py)"]
        MemMgr["MemoryManager (src/memory.py)"]
        FileParser["File Parser (src/file_parser.py)"]
    end

    subgraph Intents["Registered Intent Handlers"]
        SysInt["SystemAutomationIntent"]
        BriefInt["BriefingIntent"]
        TaskInt["TaskIntent"]
        ProjInt["ProjectIntent"]
        MemInt["MemoryIntent"]
        WeatherInt["WeatherIntent"]
    end

    subgraph Integrations["External & OS Services"]
        Ollama["Ollama Local LLM (gemma3)"]
        Search["SearchEngine (Google News RSS & Wikipedia)"]
        Wttr["wttr.in Weather API"]
        MacOS["SystemController (macOS Clock, Reminders, osascript, afplay)"]
    end

    subgraph Storage["Persistence Layer"]
        DB["Database Manager (src/db.py)"]
        SQLite[("SQLite (data/novax.db or /tmp/novax.db)")]
    end

    WebUI -->|"HTTP / JSON + Cookie or Bearer"| HTTP
    WebUI -->|"WSGI"| WSGI
    WSGI --> HTTP
    Main --> HTTP
    Main --> CLI
    HTTP --> Auth
    HTTP --> FileParser
    HTTP --> Brain
    CLI --> Brain

    Brain --> IntentMgr
    Brain --> ConvMgr
    Brain --> MemMgr
    Brain --> Search
    Brain --> Ollama

    IntentMgr --> SysInt
    IntentMgr --> BriefInt
    IntentMgr --> TaskInt
    IntentMgr --> ProjInt
    IntentMgr --> MemInt
    IntentMgr --> WeatherInt

    SysInt --> MacOS
    WeatherInt --> Wttr
    BriefInt --> Search

    Auth --> DB
    ConvMgr --> DB
    MemMgr --> DB
    SysInt --> DB
    TaskInt --> DB
    ProjInt --> DB
    BriefInt --> DB
    DB --> SQLite
```

### Component Responsibilities

| Layer | Module(s) | Responsibility |
| :--- | :--- | :--- |
| **Entry & Config** | `main.py`, `src/config.py`, `src/assistant.py` | Loads `.env` variables, configures `sys.path`, exposes `wsgi_app` (`app`) and `NOVAXRequestHandler` (`handler`), and starts CLI or Web mode. |
| **HTTP & UI** | `src/web_app.py` | Serves the single-page web application (`HTML_PAGE`), static SVG logo, REST-style JSON API endpoints, multi-threaded HTTP server (`NOVAXServer`), and `wsgi_app`. |
| **Authentication** | `src/auth.py` | Handles user registration, password hashing (PBKDF2-HMAC-SHA256), login verification, password resets, 7-day sessions, and Google OAuth 2.0 helper functions. |
| **Orchestration** | `src/brain.py`, `src/intent.py`, `src/system_prompt.py` | Coordinates conversation creation/titling, ordered intent matching, prompt assembly (settings, preferences, memories, live search, attached documents), and LLM invocation. |
| **Local AI** | `src/ai_model.py` | Calls `ollama.chat` with `gemma3` and live `Asia/Kolkata` timestamp context; provides deterministic offline fallback messaging. |
| **Intent Handlers** | `src/intents/*.py` | Six dedicated intent processors for macOS system automation, daily briefings, tasks, projects, memory commands, and weather reports. |
| **Utilities** | `src/file_parser.py`, `src/search_engine.py`, `src/system_control.py` | Extracts text from uploaded documents, queries Google News RSS and Wikipedia APIs, and executes macOS `open`, `osascript`, `afplay`, and `threading.Timer` operations. |
| **Persistence** | `src/db.py`, `src/memory.py`, `src/conversation.py` | Manages SQLite connections, schema initialization, legacy `data/memory.json` migration, and per-user CRUD operations. |

---

## Technology Stack

| Category | Technology | Role in Project |
| :--- | :--- | :--- |
| **Language** | Python 3.10+ | Primary application runtime (uses union type syntax `dict | None` and `zoneinfo`). |
| **Web Server & WSGI** | Python `http.server` (`ThreadingHTTPServer`) + custom `wsgi_app` | Serves the SPA frontend and JSON APIs locally or behind WSGI servers. |
| **Frontend** | Vanilla HTML5, CSS3, ES6+ JavaScript | Single-page deep-space workspace embedded in `src/web_app.py`. |
| **Database** | SQLite 3 (`sqlite3`) | Embedded relational database with foreign-key cascading and `user_id` isolation. |
| **Local LLM** | Ollama (`gemma3`) via `ollama>=0.4.0` | Optional local inference engine with automatic offline fallback. |
| **Document Parsing** | `PyMuPDF>=1.23.0` (`fitz`), `zipfile`, `xml.etree.ElementTree` | Optional PDF text extraction and standard-library DOCX/text/code parsing. |
| **External Data** | `urllib.request`, Google News RSS, Wikipedia API, `wttr.in` | Live news headlines, encyclopedic facts, and weather conditions. |
| **macOS Automation** | `subprocess`, `osascript`, `afplay`, `open` (`clock-alarm://`, `clock-timer://`) | Native alarms, timers, desktop notifications, Apple Reminders, app launching, and audio volume control. |
| **Testing** | Python `unittest` | Automated unit and integration test suite across 11 test modules. |

---

## Project Directory Structure

```text
NOVAX-AI/
├── .env.example                    # Template for server port and Google OAuth credentials
├── .gitignore                      # Excludes .venv, .env, __pycache__, logs, and local DB files
├── README.md                       # Project documentation
├── main.py                         # Application entry point (CLI, Web server, WSGI app export)
├── requirements.txt                # Optional dependencies (PyMuPDF, ollama)
├── data/                           # Local persistence directory (gitignored runtime DB and legacy JSON)
│   ├── novax.db                    # Auto-created SQLite database at runtime
│   └── memory.json                 # Optional legacy JSON store (auto-migrated if present)
├── docs/
│   └── screenshots/                # Web workspace UI screenshots for documentation
│       ├── 01-login.jpg
│       ├── 02-signup.jpg
│       ├── 03-chat-welcome.png
│       ├── 04-chat-conversation.jpg
│       ├── 05-conversations.jpg
│       ├── 06-memory-center.jpg
│       ├── 07-projects.jpg
│       ├── 08-tasks.jpg
│       └── 09-settings.jpg
├── src/
│   ├── ai_model.py                 # Ollama gemma3 client wrapper and offline fallback
│   ├── assistant.py                # CLI vs. Web runtime mode dispatcher
│   ├── auth.py                     # Password hashing (PBKDF2), sessions, and OAuth helpers
│   ├── brain.py                    # Core response pipeline, prompt injection, and search/table logic
│   ├── chat.py                     # Interactive CLI loop
│   ├── config.py                   # Lightweight .env loader
│   ├── conversation.py             # In-memory and SQLite-backed conversation history manager
│   ├── db.py                       # SQLite schema, migrations, and user-isolated CRUD queries
│   ├── file_parser.py              # Base64/raw text parser for PDF, DOCX, code, and data files
│   ├── intent.py                   # Priority-ordered IntentManager dispatcher
│   ├── memory.py                   # MemoryManager wrapper over SQLite memory queries
│   ├── search_engine.py            # Google News RSS and Wikipedia API client
│   ├── system_control.py           # macOS Clock, Reminders, notifications, apps, and volume controller
│   ├── system_prompt.py            # Base assistant persona, formatting, and privacy rules
│   ├── web_app.py                  # Embedded SPA frontend, HTTP request handler, and WSGI adapter
│   ├── assets/
│   │   └── logo.svg                # NOVAX-AI vector emblem
│   └── intents/
│       ├── briefing_intent.py      # Daily executive briefing generator
│       ├── memory_intent.py        # Natural-language memory save, query, and delete commands
│       ├── project_intent.py       # Natural-language project creation and listing
│       ├── system_intent.py        # Alarms, timers, app launch, and volume intent parser
│       ├── task_intent.py          # Natural-language task creation, listing, and completion
│       └── weather_intent.py       # Live weather lookup with memory/history location fallback
└── tests/
    ├── test_ai_model.py
    ├── test_assistant_capabilities.py
    ├── test_conversations.py
    ├── test_file_upload.py
    ├── test_memory_center.py
    ├── test_settings.py
    ├── test_system_automation.py
    ├── test_tasks.py
    ├── test_user_isolation.py
    ├── test_weather_memory.py
    └── test_wsgi.py
```

---

## Installation and Setup

### Prerequisites
- **Python**: Version 3.10 or higher.
- **Ollama** *(optional, required for live local LLM inference)*: Install from [ollama.com](https://ollama.com/) and pull the configured model:
  ```bash
  ollama pull gemma3
  ```
- **Operating System**: Cross-platform for web, CLI, memory, tasks, projects, and document analysis. Native desktop automation (alarms via Clock/Reminders, notifications, app launching, volume) targets **macOS**.

### Setup Steps

1. **Clone the repository**
   ```bash
   git clone https://github.com/sriramprasath1209/NOVAX-AI.git
   cd NOVAX-AI
   ```

2. **Create and activate a virtual environment**
   ```bash
   python3 -m venv .venv
   source .venv/bin/activate
   ```
   On Windows (PowerShell):
   ```powershell
   .venv\Scripts\Activate.ps1
   ```

3. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```
   > **Note**: Both packages in `requirements.txt` (`PyMuPDF>=1.23.0` and `ollama>=0.4.0`) are treated as optional by the runtime. Without `PyMuPDF`, PDF uploads return an unavailable-parser notice while DOCX, code, and text files continue to parse. Without `ollama`, `AIModel` uses its offline fallback response.

---

## Environment Configuration

`src/config.py` automatically loads key-value pairs from a `.env` file in the repository root without overriding already-exported shell environment variables.

Create `.env` from the provided template:
```bash
cp .env.example .env
```

### Supported Environment Variables

| Variable | Default | Required | Description |
| :--- | :--- | :--- | :--- |
| `PORT` | `8000` | No | Initial HTTP port for `run_server()`. Automatically probes up to 10 consecutive ports (`PORT` to `PORT + 9`) if the port is already in use. |
| `HOST` | `0.0.0.0` | No | Bind address for `NOVAXServer`. |
| `DB_PATH` | `data/novax.db` | No | Custom SQLite database file path (checked first by `_resolve_db_path()`). |
| `NOVAX_DB_PATH` | `data/novax.db` | No | Secondary custom SQLite path if `DB_PATH` is unset. |
| `GOOGLE_CLIENT_ID` | `""` | No | Google OAuth 2.0 Client ID used by `src/auth.py` OAuth helper functions. |
| `GOOGLE_CLIENT_SECRET` | `""` | No | Google OAuth 2.0 Client Secret used by `src/auth.py` OAuth helper functions. |

> **Serverless Path Resolution**: When any of `VERCEL`, `VERCEL_ENV`, `VERCEL_REGION`, `NOW_REGION`, `AWS_LAMBDA_FUNCTION_NAME`, or `LAMBDA_TASK_ROOT` is set in the environment (and `DB_PATH`/`NOVAX_DB_PATH` are unset), `src/db.py` resolves the database path to `/tmp/novax.db`. Note that `/tmp` storage in serverless environments is ephemeral across cold starts.

---

## Running the Application

### 1. Web Workspace Mode (Recommended)
Start the multi-threaded HTTP server:
```bash
python3 main.py web
```
By default, the server binds to `http://0.0.0.0:8000` (open `http://localhost:8000` in your browser).

### 2. CLI Mode
Launch the terminal chat loop (`default_user` workspace):
```bash
python3 main.py
```
Type `exit` to terminate the CLI session.

### 3. WSGI Entry Point
`main.py` exposes `app = wsgi_app` (and `handler = NOVAXRequestHandler`) for WSGI servers such as Gunicorn:
```bash
gunicorn main:app
```

### 4. Running the Test Suite
Execute all unit and integration tests using Python's built-in `unittest` runner:
```bash
python3 -m unittest discover -s tests
```
All test suites use isolated temporary SQLite databases and mocked dependencies where applicable.

---

## Application Workflow

The request lifecycle below illustrates how incoming user messages flow through authentication, intent detection, contextual enrichment, and response generation.

```mermaid
flowchart TD
    Start["User Submits Message (Web /api/chat or CLI)"] --> AuthCheck{"Authenticated Session?"}
    AuthCheck -- "No (Web API)" --> Unauthorized["HTTP 401 Unauthorized"]
    AuthCheck -- "Yes / CLI default_user" --> ConvInit["Create or Auto-Title Conversation in SQLite"]
    ConvInit --> IntentCheck["IntentManager.process(message, user_id)"]

    IntentCheck -->|"Matched Intent"| SaveIntent["Persist User + Intent Reply to SQLite"]
    SaveIntent --> ReturnReply["Return JSON / CLI Response"]

    IntentCheck -->|"No Intent Matched"| SaveUser["Persist User Message to SQLite"]
    SaveUser --> LoadCtx["Load User Settings, Response Preferences, and Memories"]
    LoadCtx --> SearchCheck{"Web Search Enabled?"}
    SearchCheck -- "News Query" --> FetchNews["Fetch Google News RSS Headlines"]
    SearchCheck -- "Factual Query" --> FetchWiki["Query Wikipedia API Extract"]
    SearchCheck -- "Disabled / General" --> DocCheck
    FetchNews --> DocCheck
    FetchWiki --> DocCheck

    DocCheck{"Attached Document Present?"}
    DocCheck -- "Yes" --> InjectDoc["Prepend Document Analysis Directive"]
    DocCheck -- "No" --> CallLLM
    InjectDoc --> CallLLM["AIModel.ask() -> Ollama gemma3 (or Offline Fallback)"]

    CallLLM --> TableCheck{"Tabular Output Requested?"}
    TableCheck -- "Missing Fenced Table" --> RetryTable["Single Post-Processing Conversion Pass"]
    TableCheck -- "Valid / Not Requested" --> SaveAI
    RetryTable --> SaveAI["Persist Assistant Message to SQLite"]
    SaveAI --> ReturnReply
```

### Intent Priority Order
`IntentManager` evaluates handlers sequentially and returns immediately on the first non-`None` response:
1. **`SystemAutomationIntent`** — Test/cancel/query/schedule alarms, countdown timers, app launching, system volume/mute.
2. **`BriefingIntent`** — Daily or morning briefing aggregation.
3. **`TaskIntent`** — Mark tasks complete, list tasks, add/remind tasks with tags.
4. **`ProjectIntent`** — List or create workspace projects.
5. **`MemoryIntent`** — Remember/forget explicit facts or list/clear personal memories.
6. **`WeatherIntent`** — Fetch live weather or weather forecast links.

---

## API Documentation

All API endpoints are served by `NOVAXRequestHandler` in `src/web_app.py` and accept/return `application/json` (except `/` and `/assets/logo.svg`). Protected endpoints require either a valid `session_id` cookie or an `Authorization: Bearer <session_id>` header, returning `401 {"error": "Unauthorized"}` otherwise.

### Authentication & Static Routes

| Method | Endpoint | Auth Required | Description |
| :--- | :--- | :--- | :--- |
| `GET` | `/` or `/index.html` | No | Serves the embedded NOVAX-AI single-page web application (`text/html`). |
| `GET` | `/assets/logo.svg` | No | Serves the NOVAX-AI SVG logo (`image/svg+xml`). |
| `GET` | `/api/auth/me` | No | Returns `{"authenticated": true, "user": {...}}` or `{"authenticated": false}`. |
| `POST` | `/api/auth/signup` | No | Registers a new user, sets `session_id` cookie, and returns user info. |
| `POST` | `/api/auth/login` | No | Validates credentials, creates a 7-day session, and sets `session_id` cookie. |
| `POST` | `/api/auth/reset-password` | No | Updates the password for an existing email account and issues a new session cookie. |
| `POST` | `/api/auth/logout` | Optional | Deletes the active server session (if present) and expires the `session_id` cookie. |

<details>
<summary>Example: Authentication Request and Response</summary>

```json
// POST /api/auth/signup
{
  "name": "Alex Rivera",
  "email": "alex@example.com",
  "password": "securepassword"
}

// 200 OK (Set-Cookie: session_id=...; Path=/; HttpOnly; SameSite=Lax)
{
  "success": true,
  "user": {
    "id": "a1b2c3d4e5f6a1b2c3d4e5f6",
    "email": "alex@example.com",
    "name": "Alex Rivera"
  }
}
```
</details>

### Chat & File Processing

| Method | Endpoint | Auth Required | Request Body / Params | Response |
| :--- | :--- | :--- | :--- | :--- |
| `POST` | `/api/chat` | Yes | `{"message": "...", "conversation_id": "..."}` | `{"reply": "...", "conversation_id": "...", "title": "..."}` |
| `POST` | `/api/files/upload` | Yes | `{"filename": "...", "file_data": "<base64>", "raw_text": "..."}` | Parsed metadata (`badge_type`, `word_count`, `line_count`, `page_count`, `truncated`, `text`, `preview`). |
| `POST` | `/api/clear` | Yes | `{}` | `{"success": true}` (clears in-memory conversation buffer). |

### Conversations & Messages

| Method | Endpoint | Auth Required | Request Body / Params | Response |
| :--- | :--- | :--- | :--- | :--- |
| `GET` | `/api/conversations` | Yes | — | Array of user conversations with `message_count`, `last_message_at`, and `last_message`. |
| `GET` | `/api/conversations/messages` | Yes | Query: `?id=<conv_id>` (or `conversation_id`) | `{"id": "...", "title": "...", "messages": [...]}`. |
| `POST` | `/api/conversations/rename` | Yes | `{"id": "...", "title": "..."}` | `{"success": true}`. |
| `POST` | `/api/conversations/delete` | Yes | `{"id": "..."}` | `{"success": true}`. |
| `POST` | `/api/messages/delete` | Yes | `{"id": <message_id>}` | `{"success": true}`. |

### Personal Memory Center

| Method | Endpoint | Auth Required | Request Body / Params | Response |
| :--- | :--- | :--- | :--- | :--- |
| `GET` | `/api/memory` | Yes | — | Nested object `{category: {key: value}}` for the authenticated user. |
| `GET` | `/api/memory/search` | Yes | Query: `?q=<term>` | Array of matching memory rows (`category`, `key`, `value`, `source`, timestamps). |
| `POST` | `/api/memory` | Yes | `{"category": "...", "key": "...", "value": "...", "source": "USER", "delete": false}` | `{"success": true, "memory": {...}}`. |
| `POST` | `/api/memory/delete` | Yes | `{"category": "...", "key": "..."}` | `{"success": true, "memory": {...}}`. |
| `POST` | `/api/memory/clear_all` | Yes | `{}` | `{"success": true, "memory": {}}`. |

### Projects & Tasks

| Method | Endpoint | Auth Required | Request Body / Params | Response |
| :--- | :--- | :--- | :--- | :--- |
| `GET` | `/api/projects` | Yes | — | Array of user projects ordered by `created_at DESC`. |
| `POST` | `/api/projects/create` | Yes | `{"name": "...", "description": "..."}` | `{"success": true, "projects": [...]}`. |
| `POST` | `/api/projects/update` | Yes | `{"id": "...", "name": "...", "description": "..."}` | `{"success": true, "projects": [...]}`. |
| `POST` | `/api/projects/delete` | Yes | `{"id": "..."}` | `{"success": true, "projects": [...]}`. |
| `GET` | `/api/tasks` | Yes | — | Array of user tasks ordered by `completed ASC, created_at DESC`. |
| `POST` | `/api/tasks/create` | Yes | `{"title": "...", "tag": "General"}` | `{"success": true, "tasks": [...]}`. |
| `POST` | `/api/tasks/toggle` | Yes | `{"id": "...", "completed": true}` | `{"success": true, "tasks": [...]}`. |
| `POST` | `/api/tasks/update` | Yes | `{"id": "...", "title": "...", "tag": "..."}` | `{"success": true, "tasks": [...]}`. |
| `POST` | `/api/tasks/delete` | Yes | `{"id": "..."}` | `{"success": true, "tasks": [...]}`. |
| `POST` | `/api/tasks/clear_completed` | Yes | `{}` | `{"success": true, "tasks": [...]}`. |

### Settings & Workspace Data

| Method | Endpoint | Auth Required | Request Body / Params | Response |
| :--- | :--- | :--- | :--- | :--- |
| `GET` | `/api/settings` | Yes | — | `{"success": true, "user": {...}, "settings": {...}}`. |
| `POST` | `/api/settings/update` | Yes | `{"response_style": "...", "web_search": true, "theme": "...", "font_size": "..."}` | `{"success": true}`. |
| `POST` | `/api/settings/profile` | Yes | `{"name": "...", "password": "..."}` | `{"success": true, "name": "..."}`. |
| `GET` | `/api/settings/export` | Yes | — | Full JSON backup (`profile`, `settings`, `memories`, `conversations`, `projects`, `tasks`). |
| `POST` | `/api/settings/clear_data` | Yes | `{}` | `{"success": true}` (clears conversations, messages, memories, projects, tasks for user). |

---

## Database Design

NOVAX-AI stores all application state in SQLite (`data/novax.db` locally or `/tmp/novax.db` in serverless runtimes). All user-owned tables reference `users(id)` with `ON DELETE CASCADE` and enforce user scoping at the query layer.

```mermaid
erDiagram
    users ||--o{ sessions : "authenticates"
    users ||--o{ memories : "personalizes"
    users ||--o{ conversations : "owns"
    users ||--o{ projects : "manages"
    users ||--o{ tasks : "tracks"
    users ||--|| settings : "configures"
    conversations ||--o{ messages : "contains"
    users ||--o{ messages : "authors"

    users {
        TEXT id PK
        TEXT email UK
        TEXT password_hash
        TEXT salt
        TEXT name
        TEXT google_id UK
        REAL created_at
    }

    sessions {
        TEXT session_id PK
        TEXT user_id FK
        REAL created_at
        REAL expires_at
    }

    memories {
        INTEGER id PK
        TEXT user_id FK
        TEXT category
        TEXT key
        TEXT value
        TEXT source
        REAL created_at
        REAL updated_at
    }

    conversations {
        TEXT id PK
        TEXT user_id FK
        TEXT title
        REAL created_at
    }

    messages {
        INTEGER id PK
        TEXT conversation_id FK
        TEXT user_id FK
        TEXT role
        TEXT content
        REAL created_at
    }

    projects {
        TEXT id PK
        TEXT user_id FK
        TEXT name
        TEXT description
        REAL created_at
    }

    tasks {
        TEXT id PK
        TEXT user_id FK
        TEXT title
        INTEGER completed
        TEXT tag
        REAL created_at
    }

    settings {
        TEXT user_id PK
        TEXT response_style
        INTEGER web_search
        TEXT theme
        TEXT font_size
        REAL updated_at
    }
```

> **Schema Notes**:
> - `memories` enforces `UNIQUE(user_id, category, key)` and automatically runs `PRAGMA table_info(memories)` column checks on startup to migrate legacy databases missing `source` or `created_at`.
> - If `data/memory.json` exists on disk, `Database._migrate_old_memory()` imports its entries into the `default_user` workspace.

---

## Screenshots and Visual Assets

### Authentication & Onboarding

| Sign In | Create Account |
| :---: | :---: |
| ![Sign In](docs/screenshots/01-login.jpg) | ![Create Account](docs/screenshots/02-signup.jpg) |

### Workspace & Productivity Panels

| Active Chat (Welcome) | Active Chat (Conversation) |
| :---: | :---: |
| ![Active Chat Welcome](docs/screenshots/03-chat-welcome.png) | ![Active Chat Conversation](docs/screenshots/04-chat-conversation.jpg) |

| Conversations Manager | Personal Memory Center |
| :---: | :---: |
| ![Conversations Manager](docs/screenshots/05-conversations.jpg) | ![Personal Memory Center](docs/screenshots/06-memory-center.jpg) |

| Projects Workspace | Task Checklist |
| :---: | :---: |
| ![Projects Workspace](docs/screenshots/07-projects.jpg) | ![Task Checklist](docs/screenshots/08-tasks.jpg) |

### Settings & Visual Identity

| Settings Panel | Vector Brand Emblem |
| :---: | :---: |
| ![Settings Panel](docs/screenshots/09-settings.jpg) | <img src="src/assets/logo.svg" alt="NOVAX-AI Brand Emblem" width="180" /> |

---

## Usage Instructions

### Web Workspace Panels
After signing up or signing in at `http://localhost:8000`, navigate using the left sidebar:
1. **Active Chat**: Send prompts, drag-and-drop or attach files (`+ File`) for context injection, and auto-create titled conversation threads.
2. **Conversations**: Filter threads (`All`, `Today`, `This Week`), search titles or message text, sort (`Newest First`, `Oldest First`, `Most Messages`), switch between Grid/List views, rename, reopen, or delete conversations.
3. **Memory**: Click any field in `Profile`, `Education`, `Career & Skills`, `Interests`, `Goals`, `Response Preferences`, `Projects`, `Routines`, or `Custom Memories` for inline editing, add/remove skill and interest chips, search memories, or clear all memories.
4. **Projects**: Create, search, edit, and delete project cards with descriptions.
5. **Tasks**: Add tasks with category tags (`General`, `Work`, `Study`, `Personal`, `Urgent`, `Coding`), use quick presets, track completion percentage, filter (`All`, `Active`, `Completed`), and clear completed items.
6. **Settings**: Update display name and password, switch AI Response Mode (`Default`, `Concise`, `Code-First`, `In-Depth`), toggle Live Web Search, and select UI Theme and Font Size.

### Natural-Language Intent Commands

| Domain | Example Prompts |
| :--- | :--- |
| **Alarms & Timers (macOS)** | `set an alarm at 7:30 AM`, `wake me up at 6:00 pm called Workout`, `set an alarm in 10 minutes`, `set a timer for 5 minutes`, `active alarms`, `test alarm`, `cancel alarm` |
| **App & Audio Control (macOS)** | `open Safari`, `launch Visual Studio Code`, `set volume to 50%`, `mute`, `unmute` |
| **Daily Briefing** | `give me my daily briefing`, `morning briefing`, `what's on my agenda today` |
| **Task Checklist** | `add task: Review PR under Coding`, `remind me to submit report`, `show my tasks`, `complete task Review PR` |
| **Projects** | `create project: NOVAX-AI with description: Local personal assistant`, `show my projects` |
| **Personal Memory** | `remember my name is Sriram`, `remember my city is Chennai`, `remember that my favorite editor is Neovim`, `show me what you remember`, `forget that Neovim`, `delete all my memories` |
| **Weather** | `what is the weather`, `weather in Tokyo`, `weather link for London` |
| **Tabular Output** | Include phrases like `in a table` or `tabular format` to instruct `Brain` to enforce a fenced Markdown table response. |

---

## Security Considerations

### Implemented Safeguards
- **Password Storage**: Passwords are hashed using `hashlib.pbkdf2_hmac('sha256', ...)` with 100,000 iterations and a unique 16-byte random salt (`secrets.token_hex(16)`). Verification uses constant-time comparison (`secrets.compare_digest`).
- **Session Tokens**: Sessions use 32-byte cryptographically random tokens (`secrets.token_hex(32)`) stored server-side with a 7-day expiration (`SESSION_DURATION`), delivered via `HttpOnly; SameSite=Lax` cookies.
- **SQL Injection Prevention & Isolation**: All SQLite statements in `src/db.py` use parameterized `?` placeholders, and queries filter explicitly by authenticated `user_id`.
- **Sensitive File Exclusion**: `.gitignore` excludes `.env`, `data/*.db`, `data/memory.json`, `.venv/`, and log files from version control.

### Current Architectural Limitations (Review Before Production Exposure)
- **Password Reset Verification**: `/api/auth/reset-password` currently updates the password for a supplied email without an out-of-band email token or OTP verification step. It should only be exposed in trusted local/private environments until token-based verification is added.
- **Transport Security**: The built-in `ThreadingHTTPServer` serves plain HTTP locally, and session cookies do not set the `Secure` attribute. Use a TLS-terminating reverse proxy (e.g., Nginx, Caddy) if deploying over a network.
- **Google OAuth Wiring**: `src/auth.py` and `src/db.py` implement Google OAuth token exchange helpers and `google_id` persistence, but `src/web_app.py` does not currently expose `/api/auth/google` or callback HTTP routes.
- **External SSL Verification**: `SearchEngine` (`src/search_engine.py`) uses `ssl._create_unverified_context()` for Google News RSS and Wikipedia requests; enable certificate verification in hardened deployments.
- **In-Memory Alarm Timers**: Scheduled alarms and timers use `threading.Timer` daemon threads in `SystemController` and do not persist across server restarts (though mirrored task entries remain in SQLite).

---

## Future Enhancements

The following capabilities are planned or partially scaffolded and are **not** currently complete in the active runtime:
- **Complete Google OAuth 2.0 Web Flow**: Expose `/api/auth/google` and `/api/auth/google/callback` endpoints in `src/web_app.py` using the existing helpers in `src/auth.py` and wire the sign-in button in the auth UI.
- **Verified Password Reset & Rate Limiting**: Add email verification tokens or MFA before password resets and rate limiting on authentication endpoints.
- **Streaming LLM Responses**: Support Server-Sent Events (SSE) or chunked streaming from Ollama to the chat UI.
- **Cross-Platform System Automation**: Extend `SystemController` beyond macOS (`darwin`) to support Linux and Windows notifications, timers, and audio controls.
- **Persistent Background Scheduler**: Persist active alarms and timers in SQLite so scheduled alerts survive server restarts.
- **UI Settings Controls for Data Export/Clear**: Add dedicated UI buttons in the Settings panel backed by the already-implemented `/api/settings/export` and `/api/settings/clear_data` endpoints.

---

## Contribution Guidelines

Contributions that improve reliability, test coverage, documentation, or cross-platform support are welcome.

1. Fork the repository and create a feature branch:
   ```bash
   git checkout -b feat/your-feature-name
   ```
2. Keep changes modular and adhere to existing user-isolation patterns (`user_id` scoping on all database access).
3. Add or update unit tests under `tests/` for any new routes, intents, or database queries.
4. Verify the full test suite passes before opening a pull request:
   ```bash
   python3 -m unittest discover -s tests
   ```
5. Submit a clear pull request describing the motivation, architectural changes, and verification steps.

---

## License

This project is intended to be licensed under the **MIT License**. Note that a `LICENSE` file has not yet been committed to the root of this repository.

---

## Author and Maintainer

**Sriram Prasath**
- GitHub: [github.com/sriramprasath1209](https://github.com/sriramprasath1209)
- Repository: [github.com/sriramprasath1209/NOVAX-AI](https://github.com/sriramprasath1209/NOVAX-AI)
