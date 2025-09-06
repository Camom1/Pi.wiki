# 
<img width="1442" height="1000" alt="deployment drawio" src="https://github.com/user-attachments/assets/2178a8ba-9c01-4f62-bdc5-54df8d76939c" />

## 1.1 Deployment Diagram (UML)

**Tech per node (as requested):**
- **User Device**: Browser over **HTTPS**.
- **App Server**: *Python 3.11, Flask 3.x, SQLAlchemy 2.x, Jinja2 3.x, pdfminer.six, Gunicorn (WSGI)/Uvicorn (ASGI); .env flags for providers and OpenAI key.*
- **Relational DB**: *SQLite (dev) / PostgreSQL or MySQL (prod)*.
- **External Services**: *OpenAI API*; *(feature-flagged)* providers: *LinkedIn, Magneto*.

**How to get the image to your Wiki:**
1) Open **draw.io/diagrams.net** → **Arrange → Insert → Advanced → PlantUML** (enable the PlantUML plugin if prompted).  
2) Paste the contents of `deployment.puml`.  
3) **File → Export as → PNG (or SVG)** → drag the exported file into your GitHub Wiki page under “1.1 Deployment”.


##

<img width="2192" height="1000" alt="deployment drawio (1)" src="https://github.com/user-attachments/assets/08a09bab-2389-41d6-8682-c63aef589cf2" />

## 1.2 Component Diagram (UML)

Paste `component.puml` the same way and export **PNG/SVG**. Place it under “1.2 Component” in the Wiki.

**Descriptions (put these right under the image in the Wiki):**
- **auth:** User authentication (register, login, logout) and session handling; uses `extensions` and `models`.
- **intake:** Multi‑step survey and resume upload; parses PDF to profile JSON (pdfminer.six); persists via `models`; may call `services`.
- **results:** Reads stored roadmap and job data and renders UI with Jinja2 templates.
- **api:** JSON endpoints for surveys, resumes, roadmap, and jobs.
- **services:** `OpenAIService` (roadmap gen) and `JobProvider` adapters (LinkedIn/Magneto) controlled by env flags.
- **models:** SQLAlchemy entities (User, Profile/Survey, Resume, Roadmap, JobMatch, …).
- **extensions:** App-wide objects: `db` (SQLAlchemy) and `login_manager`.
- **config:** `.env` / settings like `DATABASE_URL`, `OPENAI_API_KEY`, `ENABLE_LINKEDIN`, `ENABLE_MAGNETO`.
- **templates:** Jinja2 views for auth/intake/results.