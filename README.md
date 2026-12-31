# Hi, I'm Alvaro Pablo Ferrufino Buezo 👋

I am completing an **AI Engineering** specialization at 4Geeks Academy (final capstone project scheduled for February 2027), building practical technical foundations across web interfaces, data workflows, and AI-assisted applications as I prepare for AI engineering roles and UK MSc applications in Artificial Intelligence.

- 🎓 **Background:** MSc in Project Management (Politecnico di Milano) & BSc in Business Administration, with hands-on operations and logistics experience across Europe and South America.
- 🌱 **Currently training in:** Python, SQL, Pandas, NumPy, Tailwind CSS, JavaScript/TypeScript, and AI engineering workflows.
- 🎯 **Focus:** Applying data, automation, and AI to solve operational and supply chain problems.

---

## 🛠️ Tech Stack & Tools (In Training & Practice)

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=flat-square&logo=tailwind-css&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=postgresql&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white)

## 📚 Modules Completed & In Progress

* **Module 1 — Web UI Fundamentals (Tailwind CSS & Vanilla JS):**
  * UI architecture & Atomic Design, mobile-first responsive layouts (Grid, Flexbox, Tailwind breakpoints), semantic HTML5 & ARIA accessibility (`role="dialog"`, `aria-invalid`, `role="alert"`), native HTML5 form validation, and dynamic Vanilla JS flows (conditional/cascading fields, multi-step state persistence, and `blur` validation).
* **Module 2 — Command Line, Git & GitHub:**
  - File system hierarchy and relative/absolute path resolution, Bash CLI navigation and file manipulation (`pwd`, `cd`, `ls`, `mkdir`, `cp`, `mv`, `rm`, `cat`, `grep`), Git version control workflows (`status`, `add`, `commit`, `switch`, `stash`, `revert`, `reset`, `merge`, `rebase`, simplified Gitflow), and GitHub collaboration (remotes, Issues, Pull Requests, code reviews, conflict resolution, and fork/upstream workflows).
* **Module 3 — Personal Assistants with OpenClaw:**
  * 24/7 Linux VPS resource & remote access workflows (`free -h`, `top`, `df -h`, `ping`, persistent `/swapfile` via `/etc/fstab`, SSH key authentication with `chmod 400`, and VS Code Remote SSH via `~/.ssh/config`), OpenClaw core architecture (Gateway, LiteLLM routing to `openai/gpt-6-luna`, and channels) under least-privilege security boundaries, CLI setup & verification (`openclaw onboard --classic`, `openclaw.json` `baseUrl`, `openclaw status`, `openclaw tui`), and task execution with Telegram pairing (`openclaw pairing approve`), skills (`SKILL.md` across built-in/global/workspace scopes), security controls (`~/.openclaw/logs/`, `openclaw security audit`, keeping secrets out of `~/.openclaw/workspace/`), and Zapier MCP (`mcporter`) workflows for Google Docs and Google Calendar.
  
* *Upcoming modules from the AI Engineering syllabus will be documented progressively.*

---

## 📂 Portfolio Projects

### 1. Transversal Company Project (`TrackFlow`)
* **Context:** *TrackFlow* is a cross-border last-mile delivery and warehouse management scenario (US & Spain; warehouses in Los Angeles and Zaragoza, tech team in Zaragoza) focused on solving operational and technical bottlenecks across warehouse inventory, carrier routing, reverse logistics, customer experience, telemetry, and executive reporting. *(All items below are coursework deliverables, prototypes, and conceptual designs rather than production systems.)*
* 🔗 **[`alvaroferrufino-monorepo-trackflow`](https://github.com/alvaroferrufino/alvaroferrufino-monorepo-trackflow)** — Main monorepo centralizing the *TrackFlow* work:
  * **Company Selection & Initial Ideation (`company-choice.md`):** Bilingual analysis of *TrackFlow* and conceptual automation/AI proposals across warehouse operations, technology, and last-mile carrier management.
  * **Landing page `trackflow`):** Mobile-first responsive landing page (`index.html`) with semantic HTML5, Tailwind CSS, ARIA accessibility attributes, and Schema.org markup, plus an application/registration flow (`application.html` + `validation.js`).  20
  * **Telemetry Design Plan (`docs/telemetry/`):** Designed a telemetry plan (`telemetry-plan.md`) and event schema specification (`event-schemas.json`) with a standard Event Envelope, property allowlists, PII controls, `stream`/`batch` delivery decisions, and risks/exclusions
  * **Telemetry Frontend Capture (`services/` & `uis/backoffice/`):** Implemented a `POST /telemetry/events` FastAPI stub endpoint with a `TelemetryEvent` Pydantic model and a centralized frontend `TelemetryService` (`track()`) with local queueing, batch/debounce delivery, `navigator.sendBeacon` flush on `visibilitychange`, exponential backoff retries, automatic envelope metadata, PII-safe allowlisted events, and technical/business instrumentation.     21
  * **Telemetry Storage (`telemetry_events` & `services/`):** Created an append-only `telemetry_events` table in Supabase with indexes on `timestamp`, `event_type`, and JSONB `tags`, and upgraded `POST /telemetry/events` in FastAPI with per-item `TelemetryEvent` validation, partial batch acceptance (`received`, `stored`, `rejected`), and single-transaction bulk inserts without changing the frontend.    22
  * **Telemetry Report (`services/telemetry/analysis.py` & `GET /telemetry/report`):** Built a Pandas-based operational telemetry pipeline with pure metric functions (SQL filtering, UTC `datetime` parsing, JSONB `tags` extraction, and vectorized aggregations without loops) and a cached FastAPI `GET /telemetry/report` endpoint (60s TTL, ISO 8601 window with 7-day UTC default) serving JSON metrics.
  * **Business Performance Pipeline — Part 1 Design (`data/pipelines/PIPELINE_DESIGN.md`):** Documented an ETL business-KPI pipeline on top of `telemetry_events` (preserving `services/telemetry/analysis.py` and `GET /telemetry/report`), defining current-state gaps, extraction/transformation/load flows, `reporting` destination tables, idempotency and backfill/late-event strategies, audit logs, Prefect flow/task/block mappings, and planned `services/reporting/` endpoints.
  * **Business Performance Pipeline — Part 2 Resilient Implementation (`data/pipelines/pipeline.py` & `services/reporting/`):** Built a Prefect 3 (`@flow` / `@task`) ETL pipeline reading `telemetry_events` (keeping the technical telemetry route untouched) and writing idempotently to the `reporting` destination table with `retries` / `retry_delay_seconds`, `return_state=True` partial-failure isolation, task caching (`cache_key_fn` / `cache_expiration`), structured run-metadata logging, CLI execution, and three `services/reporting/` endpoints (latest run status, manual trigger, and KPI query).
  * **Business Performance Pipeline — Part 3 Subflows, Tests & Dashboard (`data/pipelines/pipeline.py`, `tests/pipelines/test_pipeline.py` & `uis/backoffice/`):** Refactored the Prefect 3 pipeline into reusable `@flow` subflows (extract, transform, load, and optional steps with `return_state=True`), added isolated unit tests with in-memory fixtures (`pytest`), preserved CLI execution, and built a stakeholder reporting dashboard consuming `services/reporting/`.
  * **Background Jobs & Nightly Telemetry Orchestration (`scripts/nightly_export.py`, `services/job_runner` & `job_runs`):** Implemented an independent background telemetry export and pipeline trigger decoupled from FastAPI, backed by a `job_runs` state machine (`pending` → `processing` → `completed` | `failed`) acting as a distributed lock, idempotency by `target_date` (defaulting to UTC yesterday or `TARGET_DATE`), CSV backup snapshots under `data/raw/`, subprocess execution of the daily KPI pipeline, structured logs, and cron scheduling.
  * **Async Task Queue & Message Broker (`docker-compose.yml`, `services/celery_app.py` & `GET /tasks/{task_id}`):** Decoupled heavy API operations into independent Celery workers backed by Dockerized Redis (`noeviction`, port `6379`) and Flower monitoring (`5555`), returning `202 Accepted` with a `task_id`, status polling (`pending`, `started`, `success`, `failure`), exponential-backoff retries (`max_retries=3`), Dead Letter Queue (DLQ) persistence on exhaustion, and structured task logs.
  * **Sales Forecasting Regression Model (`feature/sales-forecast-model` & `tests/pipelines/`):** Built a reproducible regression model (`scikit-learn` / `XGBoost` or `Random Forest` with fixed seed) over historical sales data (`data/raw/<empresa>_sales.csv`) using a strict temporal 8-year train / 2-year test split, null handling and feature scaling, test-set evaluation (`MSE`, `PSI`, `Gini`, `K2 Score`), variability-band forecast visualizations, and unit tests preventing data leakage.
  * **Progressive Subprojects & Learning Notes:** Domain models, inventory/backoffice exercises, authentication flows, incident handling, caching, testing, and structured study notes under `Aprendizaje/`.

### 2. Individual Projects & Exercises
* 🔗 **[`influencer-analytics-dashboard`](https://github.com/alvaroferrufino/influencer-analytics-dashboard)** — Mobile-first responsive analytics dashboard built with semantic HTML5 and Tailwind CSS v4 (KPI summary block, performance drivers, and operational tables/alerts).
* 🔗 [`alvaroferrufino-openclaw-connection`](https://github.com/alvaroferrufino/alvaroferrufino-openclaw-connection) — OpenClaw assistant workspace (Chaski) with operating guidelines, modular skill specs (`daily-ops-briefing`, `github-weekly-digest`, `smart-doc-drafter`).
* 🔗 [`alvaroferrufino-openclaw-connection`](https://github.com/alvaroferrufino/alvaroferrufino-openclaw-connection) — End-to-end configuration of the `Chaski` OpenClaw assistant connecting Telegram, a Zapier MCP server, Google Docs, and Google Calendar, documented with setup notes.
---

## 📫 Connect With Me

- ✉️ **Email:** [alvaroferrufino@hotmail.com](mailto:alvaroferrufino@hotmail.com)
- 💼 **LinkedIn:** [linkedin.com/in/alvaro-ferrufino](https://www.linkedin.com/in/alvaro-ferrufino/)
- 💻 **GitHub:** [@alvaroferrufino](https://github.com/alvaroferrufino)

  
