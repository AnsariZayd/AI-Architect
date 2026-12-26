# AI Software Architect

Turn a short product brief into a software design you can review. The app drafts modules, database relationships, REST endpoints and risks, then renders the design as Mermaid diagrams. You can compare the initial and revised designs when both are available.

[Open the demo](https://ai-architect-gamma.vercel.app/) · [Follow the generation logic](backend/app/services/agents/orchestrator.py) · [Read the tests](backend/tests/test_generate_extras.py)

## Try a brief

> Design a room booking service for a university. Students can reserve a room for an hour. Staff can block rooms for maintenance. Prevent overlapping bookings.

Check whether the proposed data model represents time ranges, whether the API can report a conflict and whether the risk analysis covers two people booking at once. These are useful review questions even when every field in the response is populated.

## Architecture

| Layer | Responsibility |
| --- | --- |
| [React and Vite](frontend/src) | Edit requirements, review designs, render diagrams and export results |
| [FastAPI routes](backend/app/api/routes/generate.py) | Extract TXT or PDF text, analyze requirements, generate designs and package files as ZIP |
| [AutoGen runner](backend/app/services/agents/autogen_runner.py) | Coordinate five roles through Groq and selectively revise the draft |
| [Pydantic schemas](backend/app/schemas/architecture.py) | Define request and response structures |
| [Storage](backend/app/services/storage/repository.py) | Track projects and versions in memory or PostgreSQL |

The requirements analyst extracts actors and assumptions. The system architect, database architect and API designer draft their respective components. A critic flags risks and can send selected components through up to three refinement rounds.

### How to tell which path ran

Inspect `generation_source` in the architecture response.

- `autogen_multi_agent` indicates that the multi-agent draft passed the completeness checks.
- `groq_single_pass` identifies the alternative Groq path. The orchestrator can retry incomplete drafts with feedback.
- `local_fallback` identifies a built-in template. It lets you explore the UI without a provider key. A template can be generic, even when the input is specific.

## Run locally

Use Python 3.12 as in the [backend container](backend/Dockerfile), or a compatible Python environment. For the frontend, use Node.js 22.12+ and npm.

### 1. Start the API

```sh
git clone https://github.com/AnsariZayd/AI-Architect.git
cd AI-Architect/backend
python -m venv .venv
```

Activate the environment with `.\.venv\Scripts\Activate.ps1` in PowerShell or `source .venv/bin/activate` on macOS or Linux.

```sh
python -m pip install -r requirements-dev.txt
python -m uvicorn app.main:app --reload
```

Leave `GROQ_API_KEY` and `DATABASE_URL` unset for a first run using local templates and in-memory storage. Open [the health endpoint](http://localhost:8000/api/health) and check for `"status": "ok"`.

### 2. Start the UI

From the cloned repository root in a second terminal, run the following commands.

```sh
cd frontend
npm ci
npm run dev
```

Open the Vite URL, normally [localhost:5173](http://localhost:5173). The client defaults to `http://localhost:8000`. Set `VITE_API_BASE_URL` if the backend runs elsewhere. If the UI origin changes, update `CORS_ORIGINS` on the backend too.

### 3. Inspect an API response

In [FastAPI’s interactive docs](http://localhost:8000/docs), try `POST /api/generate/architecture` with this body.

```json
{
  "requirements": "Design a room booking service for students. Prevent overlapping bookings and support maintenance blocks."
}
```

Inspect `generation_source`, `architecture`, `mermaid_code` and `er_diagram_code`. For a no-key run, expect `local_fallback`. To associate a draft with a project, include an existing `project_id` and check `persisted` and `version`.

## Optional services

- For model generation, set `GROQ_API_KEY` in your local backend environment. See [the example settings](backend/.env.example). Restart the API after configuration changes. Use fictional briefs because model requests can leave your machine.
- For persistent history, provision PostgreSQL with the [schema](backend/sql/schema.sql) and configure `DATABASE_URL`. The default in-memory store resets on restart.

## Tests and limitations

From `backend` with the environment active, run `python -m pytest -q tests`. The suite covers the health route, text and mocked PDF parsing, ZIP generation, model fallback, conditional refinement, JSON repair and CORS settings. Mocked provider responses exercise control flow. They cannot establish the quality of a live design.

The file parser accepts TXT and text-bearing PDF files. Scanned PDFs need a separate text extraction step. Review the generated design against business rules before implementation. Completeness checks alone cannot establish that it handles concurrency, access control or failure recovery.

Possible extensions include DOCX parsing, PDF export and a benchmark of briefs with explicit acceptance criteria.
