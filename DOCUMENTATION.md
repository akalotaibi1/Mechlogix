# Mechlogix — Project Documentation

> An AI-powered manufacturing plan generator that converts design descriptions or PDF uploads into structured, step-by-step manufacturing plans using Google Gemini.

**Project Type:** University / Portfolio Project  
**Platform:** Web Application (Responsive)  
**Live URL:** Deployed via Render  

---

## Table of Contents

1. [Project Overview](#1-project-overview)
2. [Technology Stack](#2-technology-stack)
3. [System Architecture](#3-system-architecture)
4. [Project Structure](#4-project-structure)
5. [Database Design (SQLite)](#5-database-design-sqlite)
6. [Authentication System](#6-authentication-system)
7. [Core Features](#7-core-features)
8. [AI Integration (Google Gemini)](#8-ai-integration-google-gemini)
9. [Prompt Engineering](#9-prompt-engineering)
10. [PDF Processing & Export](#10-pdf-processing--export)
11. [Routing & Navigation](#11-routing--navigation)
12. [UI/UX Design](#12-uiux-design)
13. [Security Considerations](#13-security-considerations)
14. [Deployment & Hosting](#14-deployment--hosting)
15. [Setup & Installation](#15-setup--installation)
16. [Environment Variables](#16-environment-variables)
17. [Known Limitations & Future Work](#17-known-limitations--future-work)

---

## 1. Project Overview

### 1.1 Problem Statement
Manufacturing planning for defense and precision engineering requires deep domain expertise. Engineers must analyze designs, estimate costs, identify equipment, evaluate risks, and plan quality checks — a time-consuming process that is often inconsistent across teams. There is no accessible tool that automates this workflow using modern AI.

### 1.2 Objectives
- Build an **AI-powered web application** that generates structured manufacturing plans from text descriptions or PDF design documents.
- Leverage **Google Gemini** (LLM) to produce detailed, JSON-structured plans with cost estimates, time estimates, quality scores, and step-by-step manufacturing instructions.
- Provide **PDF export** of generated plans for offline sharing and archival.
- Support **user authentication** via email/password and Google OAuth.
- Offer a **dashboard** with plan history, statistics, and user settings.
- Deploy as a **production-ready web application** on Render.

### 1.3 Target Audience
- Manufacturing engineers and production planners
- Defense and precision engineering teams
- Engineering students studying manufacturing processes
- Small manufacturing businesses seeking AI-assisted planning

---

## 2. Technology Stack

### 2.1 Backend
| Technology | Purpose |
|---|---|
| **Python 3** | Core programming language |
| **Flask** | Lightweight web framework (routes, templates, sessions) |
| **SQLite** | Embedded relational database (file-based, zero-config) |
| **Werkzeug** | Password hashing and security utilities |
| **python-dotenv** | Environment variable management |
| **Gunicorn** | Production WSGI HTTP server |

### 2.2 AI & Document Processing
| Technology | Purpose |
|---|---|
| **Google Generative AI (Gemini)** | LLM for manufacturing plan generation |
| **PyMuPDF (fitz)** | PDF text extraction from uploaded documents |
| **ReportLab** | PDF generation for plan export |

### 2.3 Frontend
| Technology | Purpose |
|---|---|
| **Jinja2 Templates** | Server-side HTML rendering (Flask built-in) |
| **Vanilla CSS** | Custom styling (`static/styles.css`) |
| **Vanilla JavaScript** | Client-side interactivity (`static/app.js`) |

### 2.4 Development & Deployment
| Tool | Purpose |
|---|---|
| **Git / GitHub** | Version control |
| **Render** | Cloud deployment (free tier) |
| **run.bat** | Windows local development launcher |

---

## 3. System Architecture

```
┌─────────────────────────────────────────────────────────┐
│                    CLIENT (Browser)                      │
│                                                          │
│  Jinja2 HTML Templates + CSS + JavaScript                │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐   │
│  │  index   │ │dashboard │ │ new-plan │ │ plan-    │   │
│  │  .html   │ │  .html   │ │  .html   │ │detail.html│  │
│  └────┬─────┘ └────┬─────┘ └────┬─────┘ └────┬─────┘   │
│       └─────────────┴────────────┴─────────────┘         │
│                           │                              │
└───────────────────────────┼──────────────────────────────┘
                            │
              ┌─────────────┼─────────────┐
              │             │             │
              ▼             ▼             ▼
   ┌──────────────┐ ┌─────────────┐ ┌──────────────┐
   │  Flask App   │ │   Google    │ │   Google     │
   │  (app.py)    │ │   Gemini    │ │   OAuth 2.0  │
   │              │ │   API       │ │              │
   │ • Routes     │ │             │ │ • Login      │
   │ • Auth       │ │ • Generate  │ │ • Callback   │
   │ • Sessions   │ │   Content   │ │ • User Info  │
   │ • PDF Export │ │ • JSON Mode │ │              │
   └──────┬───────┘ └─────────────┘ └──────────────┘
          │
          ▼
   ┌──────────────┐
   │   SQLite DB  │
   │ mechlogix.db │
   │              │
   │ • users      │
   │ • plans      │
   └──────────────┘
```

### Data Flow
1. **User opens app** → Flask serves the landing page or redirects authenticated users to the dashboard.
2. **Authentication** → Email/password (Werkzeug hashing) or Google OAuth 2.0 flow.
3. **Plan creation** → User submits design text or uploads a PDF → text is extracted → sent to Gemini API.
4. **AI processing** → Gemini returns a structured JSON manufacturing plan (or raw text on failure).
5. **Storage** → Plan data (raw response, parsed JSON, metadata) is saved to SQLite.
6. **PDF export** → ReportLab generates a formatted A4 PDF from the stored plan data.

---

## 4. Project Structure

```
Mechlogix/
├── static/                      # Frontend static assets
│   ├── app.js                   # Client-side JavaScript
│   └── styles.css               # Global stylesheet
│
├── templates/                   # Jinja2 HTML templates
│   ├── index.html               # Landing page (public)
│   ├── login.html               # Login & registration page
│   ├── dashboard.html           # User dashboard (stats + recent plans)
│   ├── new-plan.html            # Plan creation form (text / PDF)
│   ├── plan-detail.html         # Plan detail view (parsed + raw tabs)
│   ├── history.html             # Full plan history listing
│   ├── settings.html            # User profile settings
│   ├── hero.jpg                 # Landing page hero image
│   ├── how-it-works.jpg         # "How it works" section image
│   └── cta.jpg                  # Call-to-action section image
│
├── app.py                       # Main Flask application (routes, logic)
├── database.py                  # SQLite database operations (CRUD)
├── prompts.py                   # Gemini prompt template builder
├── list_models.py               # Utility: list available Gemini models
├── requirements.txt             # Python dependencies
├── .env.example                 # Environment variable template
├── .gitignore                   # Git ignore rules
├── render.yaml                  # Render deployment configuration
├── run.bat                      # Windows local dev launcher script
└── DOCUMENTATION.md             # This file
```

---

## 5. Database Design (SQLite)

SQLite is used as the primary database via a local file `mechlogix.db`. The database is initialized on app startup with WAL journal mode and foreign key enforcement.

### 5.1 Tables Overview

| Table | Purpose | Key Fields |
|---|---|---|
| `users` | User accounts | `id`, `name`, `email`, `password_hash`, `preferred_llm`, `theme`, `created_at` |
| `plans` | Generated manufacturing plans | `id`, `user_id`, `title`, `input_type`, `input_text`, `raw_response`, `parsed_json`, `status`, `created_at` |

### 5.2 Users Table Schema
```sql
CREATE TABLE users (
    id            INTEGER PRIMARY KEY AUTOINCREMENT,
    name          TEXT NOT NULL,
    email         TEXT NOT NULL UNIQUE,
    password_hash TEXT NOT NULL,
    preferred_llm TEXT NOT NULL DEFAULT 'Gemini',
    theme         TEXT NOT NULL DEFAULT 'dark',
    created_at    TEXT NOT NULL
);
```

### 5.3 Plans Table Schema
```sql
CREATE TABLE plans (
    id            INTEGER PRIMARY KEY AUTOINCREMENT,
    user_id       INTEGER NOT NULL,
    title         TEXT NOT NULL,
    input_type    TEXT NOT NULL,          -- 'text' | 'pdf'
    input_text    TEXT NOT NULL,          -- original input or extracted PDF text
    raw_response  TEXT NOT NULL,          -- raw Gemini output
    parsed_json   TEXT,                   -- structured JSON (nullable)
    status        TEXT NOT NULL,          -- 'completed' | 'raw_only' | 'failed'
    created_at    TEXT NOT NULL,
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE
);
```

### 5.4 Plan Status Flow
```
User submits input
        │
        ▼
  Gemini generates response
        │
   ┌────┴────┐
   │         │
   ▼         ▼
completed  raw_only
(valid JSON) (non-JSON output, raw text saved)
```

- **completed**: Gemini returned valid JSON that was successfully parsed.
- **raw_only**: Gemini returned a response, but it could not be parsed as JSON. The raw text is preserved.
- **failed**: An error occurred during generation (stored via flash message, plan not saved).

---

## 6. Authentication System

### 6.1 Methods Supported
1. **Email/Password Registration** — Standard sign-up with name, email, and password.
2. **Email/Password Login** — Standard sign-in with email and password.
3. **Google OAuth 2.0** — One-click sign-in via Google (optional, requires config).

### 6.2 Implementation

- **Password hashing** is handled by `werkzeug.security` (`generate_password_hash` / `check_password_hash`).
- **Session management** uses Flask's built-in cookie-based sessions. On login, `user_id`, `user_name`, and `auth_source` are stored in the session.
- **Google OAuth** uses a manual OAuth 2.0 authorization-code flow (no third-party OAuth library). The flow includes CSRF protection via a `state` token stored in the session.
- Google OAuth is **conditionally enabled** — only if `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET`, and `GOOGLE_REDIRECT_URI` are all set in the environment.

### 6.3 Auth State Flow
```
App request → @app.before_request (load_current_user)
  ├── session['user_id'] exists → fetch user from DB → set g.user
  │     └── user not found → clear session
  └── no session → g.user = None
```

### 6.4 Protected Routes
The `@login_required` decorator redirects unauthenticated users to `/login` with a flash message. Protected routes include: `/dashboard`, `/new-plan`, `/plan/<id>`, `/plan/<id>/export`, `/history`, `/settings`, `/delete-plan/<id>`.

---

## 7. Core Features

### 7.1 Landing Page
**Route:** `/`

- Public marketing page with hero section, "How It Works" explanation, and call-to-action.
- Authenticated users are automatically redirected to `/dashboard`.

### 7.2 Dashboard
**Route:** `/dashboard`  
**Auth:** Required

- Displays **key statistics**: total plans generated, completed plans, last activity timestamp.
- Shows the **5 most recent plans** with title, status badge, input type, and creation time.
- Quick-action links to create a new plan or view full history.

### 7.3 Plan Generation
**Route:** `/new-plan`  
**Auth:** Required

This is the core feature of the application:

1. **Input Mode Selection** — User chooses between text input or PDF upload.
2. **Text Input** — User types or pastes a design description (e.g., materials, tolerances, dimensions).
3. **PDF Upload** — User uploads a PDF design document. Text is extracted using PyMuPDF.
4. **AI Processing** — The extracted text is sent to Google Gemini with a structured manufacturing prompt.
5. **Result Storage** — The raw response, parsed JSON (if valid), and metadata are saved to the database.
6. **Redirect** — User is redirected to the plan detail page.

**Validation:**
- At least one input (text or PDF) must be provided.
- PDF must contain extractable text (image-only PDFs are rejected with a warning).

### 7.4 Plan Detail View
**Route:** `/plan/<plan_id>`  
**Auth:** Required

- **Manufacturing Plan Tab** (if JSON was parsed successfully):
  - Plan summary and design analysis
  - Cost estimate (min–max range)
  - Time estimate (min–max business days)
  - Quality score (0–100)
  - Step-by-step manufacturing instructions with equipment, materials, quality checks, and risks
  - XAI explainability factors with percentage scores
  - Digital twin simulation metrics (yield, accuracy, optimized cost/time, compliance, risk count)
- **Raw Response Tab** — Shows the raw Gemini output text.
- **Export to PDF** button.

### 7.5 Plan History
**Route:** `/history`  
**Auth:** Required

- Lists up to 100 of the user's generated plans.
- Each entry shows title, status badge, input type, and creation timestamp.
- Links to individual plan detail pages.

### 7.6 PDF Export
**Route:** `/plan/<plan_id>/export`  
**Auth:** Required

- Generates a professional A4 PDF using ReportLab.
- Includes: title, metadata, original input, cost/time metrics table, plan summary, design analysis, all manufacturing steps with equipment/materials/risks, XAI factors, simulation data, and raw response.
- Downloads as `<plan-title>.pdf`.

### 7.7 User Settings
**Route:** `/settings`  
**Auth:** Required

- Edit profile: name, email.
- Set preferred LLM (default: Gemini — currently the only supported model).
- Toggle theme: dark / light mode.
- Email uniqueness is validated before saving.

### 7.8 Plan Deletion
**Route:** `/delete-plan/<plan_id>` (POST)  
**Auth:** Required

- Deletes a specific plan owned by the authenticated user.
- Returns to dashboard with success/failure flash message.

---

## 8. AI Integration (Google Gemini)

### 8.1 Overview
**Provider:** Google Generative AI (Gemini)  
**Default Model:** `gemini-2.5-flash`  
**File:** `app.py` → `generate_plan_content()`

The app uses the `google-generativeai` Python SDK to call the Gemini API with structured JSON output mode.

### 8.2 Configuration
```python
genai.configure(api_key=GEMINI_API_KEY)
model = genai.GenerativeModel(GEMINI_MODEL)
response = model.generate_content(
    prompt,
    generation_config={
        "temperature": 0.2,                    # Low temperature for deterministic output
        "response_mime_type": "application/json" # Force JSON response format
    },
)
```

### 8.3 Response Processing
1. Raw response text is extracted from `response.text`.
2. Markdown code fences (` ```json `, ` ``` `) are stripped via `clean_gemini_response()`.
3. The cleaned text is parsed as JSON.
4. If parsing succeeds → status = `completed`, parsed data is stored.
5. If parsing fails → status = `raw_only`, raw text is preserved for the user.

### 8.4 Title Generation
Plan titles are auto-generated from:
1. The `plan_summary` field of the parsed JSON (first 80 characters), OR
2. The first 80 characters of the user's input text, OR
3. A timestamp-based fallback: `Plan 2026-05-08 15:04`.

### 8.5 Model Discovery
The `list_models.py` utility script lists all available Gemini models that support `generateContent`, useful for verifying API access and selecting models.

---

## 9. Prompt Engineering

**File:** `prompts.py` → `build_manufacturing_prompt()`

The prompt is designed for defense and precision engineering manufacturing planning. It enforces strict JSON output with a defined schema.

### 9.1 Output Schema

```json
{
  "plan_summary": "string",
  "design_analysis": "string",
  "cost_estimate": { "min": "number", "max": "number" },
  "time_estimate": { "min_days": "number", "max_days": "number" },
  "quality_score": "number (0-100)",
  "steps": [
    {
      "step": "number",
      "name": "string",
      "subtitle": "string",
      "description": "string",
      "equipment": ["string"],
      "materials": ["string"],
      "quality_checks": ["string"],
      "risks": [{ "issue": "string", "mitigation": "string" }]
    }
  ],
  "xai_factors": [{ "label": "string", "score": "number (0-100)" }],
  "simulation": {
    "yield_pct": "number",
    "accuracy": "string",
    "optimized_cost": "number",
    "optimized_days": "number",
    "compliance_pct": "number",
    "risk_count": "number"
  }
}
```

### 9.2 Prompt Rules
- `quality_score` and `xai_factors[].score` are on a 0–100 scale.
- 4–7 manufacturing steps are generated per plan.
- Cost and time estimates must be min ≤ max.
- No markdown, no code fences — raw JSON only.
- Uncertain values use reasonable estimates instead of null.

---

## 10. PDF Processing & Export

### 10.1 PDF Text Extraction (Input)
**Library:** PyMuPDF (`fitz`)  
**Function:** `extract_pdf_text()`

- Reads uploaded PDF bytes into a `fitz.Document`.
- Iterates all pages and extracts text via `page.get_text()`.
- Returns concatenated text. Returns empty string if no text is found.

### 10.2 PDF Generation (Export)
**Library:** ReportLab  
**Function:** `build_plan_pdf()`

- Generates a formatted A4 PDF with custom styles (title, headings, subheadings, body, monospace).
- Uses branded colors: `#142033` (dark navy), `#00a884` (green accent), `#26384d` (body text).
- Includes structured tables for cost/time metrics and simulation data.
- Raw response is rendered in monospace font on a separate page.
- XML-safe text escaping via `xml.sax.saxutils.escape()`.

---

## 11. Routing & Navigation

### 11.1 Route Structure

| Route | Method | Page | Auth Required |
|---|---|---|---|
| `/` | GET | Landing page | No |
| `/login` | GET, POST | Login & registration | No |
| `/auth/google` | GET | Google OAuth initiation | No |
| `/auth/google/callback` | GET | Google OAuth callback | No |
| `/logout` | GET | Sign out | No |
| `/dashboard` | GET | User dashboard | Yes |
| `/new-plan` | GET, POST | Plan creation form | Yes |
| `/plan/<plan_id>` | GET | Plan detail view | Yes |
| `/plan/<plan_id>/export` | GET | PDF download | Yes |
| `/history` | GET | Full plan history | Yes |
| `/settings` | GET, POST | Profile settings | Yes |
| `/delete-plan/<plan_id>` | POST | Delete a plan | Yes |
| `/template-assets/<path>` | GET | Serve template images | No |

### 11.2 Template Globals
The `@app.context_processor` injects these into all templates:
- `current_user` — The authenticated user object (or `None`).
- `oauth_enabled` — Boolean indicating if Google OAuth is configured.
- `badge_class()` — Maps plan status to CSS badge class.
- `format_datetime()` — Formats ISO datetime to human-readable string.
- `time_ago()` — Converts timestamps to relative time (e.g., "5m ago").
- `humanize_input_type()` — Converts `pdf`/`text` to display labels.
- `clamp_percent()` — Clamps numeric values to 0–100 range.
- `theme_class` — CSS class for dark/light theme.

---

## 12. UI/UX Design

### 12.1 Design Principles
- **Dark theme by default** — Modern dark UI with a light theme toggle.
- **Server-rendered pages** — Fast initial loads via Jinja2 templates, no SPA complexity.
- **Flash messages** — Contextual feedback (success, warning) via Flask's flash system.
- **Tabbed views** — Plan detail page uses tabs for Manufacturing Plan vs. Raw Response.
- **Status badges** — Color-coded badges (`badge-success`, `badge-warning`, `badge-danger`) for plan statuses.

### 12.2 Styling
- **Single CSS file** — `static/styles.css` for all pages.
- **Theme support** — CSS class `theme-dark` / `theme-light` applied to the body.
- **No CSS framework** — Custom vanilla CSS for full design control.

### 12.3 Pages
| Page | Description |
|---|---|
| **Landing** | Hero section, feature highlights, "How It Works", CTA |
| **Login** | Dual-panel: sign-in and create-account forms, optional Google button |
| **Dashboard** | Stats cards, recent plans list, quick actions |
| **New Plan** | Text area or PDF upload with input mode toggle |
| **Plan Detail** | Tabbed view with structured data and raw output |
| **History** | Scrollable list of all past plans |
| **Settings** | Profile form with name, email, LLM preference, theme |

---

## 13. Security Considerations

| Area | Implementation |
|---|---|
| **Password Storage** | Werkzeug's `generate_password_hash` (PBKDF2 by default) |
| **Session Security** | Flask signed cookies with `SECRET_KEY` |
| **OAuth CSRF** | Random `state` token stored in session, validated on callback |
| **SQL Injection** | Parameterized queries throughout `database.py` |
| **XSS Prevention** | Jinja2 auto-escaping + `xml.sax.saxutils.escape()` for PDF content |
| **Access Control** | `@login_required` decorator + plan ownership checks (`user_id` matching) |
| **API Key Protection** | Keys stored in `.env`, never committed (`.gitignore`) |
| **Input Validation** | Server-side checks for required fields, email uniqueness, file content |
| **Foreign Keys** | SQLite foreign key enforcement enabled (`PRAGMA foreign_keys = ON`) |

---

## 14. Deployment & Hosting

### 14.1 Render Deployment
The app is deployed on **Render** (free tier) as a Python web service.

### 14.2 Deployment Configuration (`render.yaml`)
```yaml
services:
  - type: web
    name: mechlogix
    env: python
    plan: free
    buildCommand: pip install -r requirements.txt
    startCommand: gunicorn app:app
    envVars:
      - key: GEMINI_API_KEY
        sync: false
      - key: SECRET_KEY
        generateValue: true
      - key: GEMINI_MODEL
        value: gemini-2.5-flash
      - key: GOOGLE_CLIENT_ID
        value: ""
      - key: GOOGLE_CLIENT_SECRET
        value: ""
      - key: GOOGLE_REDIRECT_URI
        value: ""
```

### 14.3 Production Server
- **Gunicorn** serves the Flask app in production (`gunicorn app:app`).
- `SECRET_KEY` is auto-generated by Render for each deployment.
- `GEMINI_API_KEY` must be manually configured in the Render dashboard.

---

## 15. Setup & Installation

### 15.1 Prerequisites
- **Python 3.9+**
- **pip** (Python package manager)
- **Google Gemini API key** (from Google AI Studio)
- **Git**

### 15.2 Clone & Install
```bash
# Clone the repository
git clone https://github.com/Nasir650/Mechlogix.git
cd Mechlogix

# Create virtual environment
python -m venv .venv

# Activate (Windows)
.venv\Scripts\activate
# Activate (macOS/Linux)
source .venv/bin/activate

# Install dependencies
pip install -r requirements.txt
```

### 15.3 Environment Setup
Create a `.env` file in the project root:
```env
GEMINI_API_KEY=your_gemini_api_key
SECRET_KEY=your_flask_secret
GEMINI_MODEL=gemini-2.5-flash

# Optional — Google OAuth (leave blank to disable)
GOOGLE_CLIENT_ID=
GOOGLE_CLIENT_SECRET=
GOOGLE_REDIRECT_URI=
```

### 15.4 Run Development Server
```bash
python app.py
```
The app will be available at `http://127.0.0.1:5000`.

### 15.5 Windows Quick Start
Double-click `run.bat` — it automatically creates a virtual environment, installs dependencies, and starts the server.

### 15.6 Dependencies (`requirements.txt`)
| Package | Purpose |
|---|---|
| `flask` | Web framework |
| `pymupdf` | PDF text extraction |
| `google-generativeai` | Gemini API client |
| `python-dotenv` | `.env` file loading |
| `werkzeug` | Password hashing, utilities |
| `gunicorn` | Production WSGI server |
| `reportlab` | PDF generation |

---

## 16. Environment Variables

| Variable | Description | Required |
|---|---|---|
| `GEMINI_API_KEY` | Google Gemini API key | Yes |
| `SECRET_KEY` | Flask session signing secret | Yes |
| `GEMINI_MODEL` | Gemini model name (default: `gemini-2.5-flash`) | No |
| `GOOGLE_CLIENT_ID` | Google OAuth client ID | No |
| `GOOGLE_CLIENT_SECRET` | Google OAuth client secret | No |
| `GOOGLE_REDIRECT_URI` | Google OAuth redirect URL | No |

> **Note:** Google OAuth is automatically disabled if any of the three OAuth variables are missing or empty.

---

## 17. Known Limitations & Future Work

### 17.1 Current Limitations
- **SQLite** is file-based and not suitable for high-concurrency production deployments. Data is lost on Render free-tier redeployments.
- **Single LLM** — Only Google Gemini is supported; the `preferred_llm` user setting is stored but not functional for model switching.
- **No real-time collaboration** — Plans are single-user, no sharing or team features.
- **Image-only PDFs** — PDFs without extractable text (scanned images) are not supported (no OCR).
- **No input history/versioning** — Editing a plan creates a new one; there is no revision history.
- **Render free tier** — The service may spin down after inactivity and take ~30 seconds to cold-start.

### 17.2 Future Enhancements
- **PostgreSQL migration** — Replace SQLite with PostgreSQL for persistent, production-grade storage.
- **Multi-LLM support** — Allow users to choose between Gemini, GPT-4, Claude, etc.
- **OCR for scanned PDFs** — Integrate Tesseract or Google Vision for image-based PDF text extraction.
- **Plan comparison** — Side-by-side comparison of plans generated from different inputs.
- **Team collaboration** — Shared workspaces, plan sharing, and role-based access.
- **CAD file support** — Accept STEP, IGES, or DXF files as input alongside text and PDF.
- **Cost database integration** — Connect to real material/equipment cost databases for more accurate estimates.
- **API endpoints** — RESTful API for programmatic plan generation and retrieval.
- **Mobile app** — React Native or Flutter companion app.
- **Webhook notifications** — Email or Slack notifications when plans are generated.

---

*Document last updated: May 8, 2026*  
*Project repository: https://github.com/Nasir650/Mechlogix*
