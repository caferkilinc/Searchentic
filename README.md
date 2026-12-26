# Searchentic — Multi-Agent Research Assistant

**Searchentic** is a modular, source-grounded Multi-Agent Research Assistant built with **LangGraph**, **LangChain**, **Google Gemini**, **Tavily Search**, **arXiv**, **SQLAlchemy**, **ReportLab**, and **Streamlit** (P04 — Generative AI Course Project).

Instead of wrapping a single LLM call in a chat UI, Searchentic orchestrates six specialized agents that plan, search web and academic literature concurrently, synthesize evidence, critique completeness and citation validity, trigger targeted refinement loops, and generate verifiable reports with numbered citations.

---

## Key Features

- **Six-Agent LangGraph Workflow:** Planner, Web Research, Academic Research, Analysis, Critic (with conditional refinement loop), and Writer agents communicating over a strongly typed shared state.
- **Concurrent Retrieval & Safe State Merging:** Web and academic searches execute in parallel with custom LangGraph reducers.
- **Deterministic Source Registry & Citation Validation:** Stable source IDs, URL/DOI normalization, duplicate filtering, and structural validation of every `[n]` citation.
- **Configurable Research Modes:** `Quick`, `Standard`, and `Deep` profiles with configurable subtopic, query, source, retry, and token/API budgets.
- **Bilingual Output:** Supports **English** (`en`) and **Turkish** (`tr`) reports, including Unicode-compatible PDF export.
- **Persistence, History & Analytics:** SQLite + SQLAlchemy storage for sessions, sources, evidence, Critic iterations, agent telemetry and token usage; searchable history; analytics computed only from stored data.
- **Exports:** PDF (paginated, Turkish-safe fonts), Markdown and JSON, with citation-validation and heuristic-quality notes.
- **Course-aligned NLP checks:** from-scratch TF-IDF + cosine similarity (SENG 481 Week 6) for near-duplicate sources and subtopic coverage. See [Course Mapping](docs/COURSE_MAPPING.md).
- **Academic Benchmark Module:** System A (single agent, same tools) vs System B (six agents) on 12 questions across 8 domains. Metrics carry provenance labels (deterministic, lexical, LLM-judge, human), with paired sign tests and blind human review. See [Evaluation Methodology](docs/EVALUATION_METHODOLOGY.md).

---

## System Architecture

```mermaid
flowchart TD
    Q["User Research Query"] --> P["Planner Agent"]
    P --> W["Web Research Agent (Tavily)"]
    P --> A["Academic Research Agent (arXiv / OpenAlex)"]
    W --> AN["Analysis Agent"]
    A --> AN
    AN --> C["Critic Agent"]
    C -- "Insufficient & Retries Left" --> W
    C -- "Insufficient & Retries Left" --> A
    C -- "Sufficient or Max Retries" --> WR["Writer Agent"]
    WR --> R["Final Report (PDF / MD / JSON)"]
```

For deeper documentation, see:
- [Project Plan](docs/PROJECT_PLAN.md)
- [Architecture](docs/ARCHITECTURE.md)
- [Agent Design](docs/AGENT_DESIGN.md)
- [Database Design](docs/DATABASE_DESIGN.md)
- [Evaluation Methodology](docs/EVALUATION_METHODOLOGY.md)
- [Development Progress](docs/DEVELOPMENT_PROGRESS.md)
- [Course Mapping (SENG 481)](docs/COURSE_MAPPING.md)

---

## Installation & Setup

Requires Python 3.11+ (verified with 3.11 and 3.14).

1. **Create and activate a virtual environment:**
   ```bash
   python -m venv .venv
   # Windows PowerShell:
   .venv\Scripts\Activate.ps1
   ```
2. **Install dependencies:**
   ```bash
   pip install -r requirements.txt        # runtime only
   pip install -r requirements-dev.txt    # + pytest, pypdf, ruff, coverage (for development)
   ```
   `requirements-lock.txt` pins the exact versions of the tested environment.
3. **Configure environment variables:** copy `.env.example` to `.env` and add your keys:
   ```bash
   copy .env.example .env
   ```
   - Required for live research: `GOOGLE_API_KEY` (Gemini) and `TAVILY_API_KEY` (web search).
   - Optional: `OPENAI_API_KEY`, `GROQ_API_KEY`, `OLLAMA_BASE_URL`, `OPENALEX_EMAIL`, pricing variables for cost estimates.
   - Without keys, everything runs in a clearly labelled offline demo mode.
   - **Free-tier limits:** a free Gemini key can have a small daily request quota per model (the API reported 20 requests/day for `gemini-3.5-flash` in November 2026). One quick multi-agent run makes about 6–8 requests. If the quota is used up, the app says so and shows when it resets. Pick another model in Settings, or enable billing for heavier use such as the benchmark.

### Docker (optional)

```bash
docker compose up --build      # http://localhost:8501
```

- The container reads API keys from `.env` at runtime and runs as a non-root user.
- The database and reports are kept on named volumes.
- The port is published on `127.0.0.1` only.

---

## Web Dashboard (Streamlit)

```bash
streamlit run app.py        # http://localhost:8501
```

Pages: **New research** (live Agent Activity panel), **Results** (report, findings, sources, quality, agents, export), **History**, **Analytics**, and **Settings**. Without API keys the app runs in a clearly labelled demo mode. See the [Demo Guide](docs/DEMO_GUIDE.md).

---

## Command-Line Usage

```bash
# Offline demo (mock LLM + mock search, no API keys, results are synthetic)
python main.py --query "Solid-state battery manufacturing bottlenecks" --provider mock --depth quick

# Live run (needs GOOGLE_API_KEY and TAVILY_API_KEY), Turkish report, export PDF + Markdown
python main.py --query "Yapay zeka destekli siber güvenlik" --depth standard --language tr --export pdf md

# Research history
python main.py --history                      # list stored sessions
python main.py --history battery              # search
python main.py --show <research_id>           # print a stored report
python main.py --export-id <research_id> --export json
python main.py --delete <research_id>         # removes DB records and exported files
```

Progress is printed like a training loop:

```text
========== Iteration 1 ==========
[planner_agent] started
[planner_agent] done in 1.84s - Planned 3 subtopics, 3 web queries, and 1 academic queries.
[academic_research_agent] started
[web_research_agent] started
...
```

---

## Benchmark (System A vs System B)

```bash
python -m evaluation.benchmark_runner --provider mock --limit 3        # offline pipeline check (not findings)
python -m evaluation.benchmark_runner --provider gemini --dry-run      # plan + worst-case API budget
python -m evaluation.benchmark_runner --provider gemini --allow-live   # real benchmark (paid API calls)
```

Results: `reports/benchmarks/<run_id>/` (JSON, Markdown, HTML charts) and *Evaluation → Benchmark* in the dashboard (including blind human review).

---

## Running Tests

```bash
pytest                                   # offline: all external APIs are mocked, live tests skipped
pytest -m integration                    # only integration tests
pytest --cov=. --cov-report=term         # with coverage
ruff check .                             # static analysis (pyflakes + bugbear rules)
```

Optional live tests call real APIs (Gemini, Tavily, arXiv) and may cost money:

```powershell
$env:RUN_LIVE_TESTS = "1"; pytest -m live
```

> **Current Status:** Phases 1–6 implemented and tested offline (102 tests). A live benchmark has not been run yet (requires API keys). Next: Phase 7 (final QA, clean-install check, Docker). See [Development Progress](docs/DEVELOPMENT_PROGRESS.md).
