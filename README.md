<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0d1117,55:161b22,100:1f6feb&height=165&section=header&text=Tanguturi%20B&fontSize=44&fontColor=f0f6fc&fontAlignY=38&desc=Computer%20Science%20Engineering%20Undergraduate%20%7C%20India&descSize=16&descColor=8b949e&descAlignY=62" width="100%" alt="Tanguturi B — Computer Science Engineering Undergraduate, India" />

**B.Tech CSE (3rd Year)** · Software Engineering · Python Backend Development · AI-Powered Applications

<sub>Building tested backend APIs, full-stack web applications, and local-first Retrieval-Augmented Generation (RAG) systems.</sub>

<br /><br />

[![Featured Project — RIA](https://img.shields.io/badge/Featured%20Project-RIA%20(RAG)-1f6feb?style=for-the-badge&logo=fastapi&logoColor=white)](https://github.com/tanguturi-b/RAG-Research-Assistant)
[![GitHub Profile](https://img.shields.io/badge/GitHub-tanguturi--b-161b22?style=for-the-badge&logo=github&logoColor=f0f6fc)](https://github.com/tanguturi-b)
[![All Repositories](https://img.shields.io/badge/Repositories-Public%20Code-30363d?style=for-the-badge&logo=git&logoColor=58a6ff)](https://github.com/tanguturi-b?tab=repositories)

</div>

---

## Overview

I am a Computer Science Engineering undergraduate focused on **software engineering, Python backend development, and AI-powered applications**. My public work centers on building practical, end-to-end systems—from a **local-first RAG research platform** with hybrid retrieval, cross-encoder reranking, and automated tests, to **full-stack Flask web applications** featuring authentication, relational data modeling, REST APIs, and LLM integration.

---

## Featured Project

### [Research Intelligence Assistant (RIA)](https://github.com/tanguturi-b/RAG-Research-Assistant)

A **local-first AI research assistant** for ingesting academic PDFs, comparing papers, and generating source-grounded answers with citations—engineered to run offline on constrained local hardware without external LLM APIs.

<table>
<tr>
<td width="58%" valign="top">

**Engineering Decisions & Architecture**

- **Lightweight Local Inference:** Runs `all-MiniLM-L6-v2` embeddings and `ms-marco-MiniLM-L6-v2` cross-encoder reranking directly via **ONNX Runtime**, **HuggingFace Tokenizers**, and **NumPy** (`8` production dependencies), avoiding heavy deep-learning frameworks. Tuned for low-memory, single-worker execution with bounded thread counts and batch sizes.
- **Hybrid Retrieval Pipeline:** Combines a custom **BM25** lexical retriever and a custom NumPy cosine **`VectorStore`** using **Reciprocal Rank Fusion (`k=60`)** with per-retriever chunk deduplication to prevent double-counting.
- **Grounded Generation & Citation Integrity:** Integrates local **Ollama (`qwen2.5:3b` default)** behind a server-side source registry and regex citation sanitizer that strips unknown, malformed, or incomplete citation tokens and returns `"Insufficient evidence"` when context is missing.
- **Operational & API Hardening:** Includes **SHA-256** PDF deduplication, `%PDF-` header validation, `15 MB` upload cap, upload concurrency limiting, optional constant-time (`hmac.compare_digest`) admin token checks, and sliding-window rate limiting across endpoints.
- **Retrieval Evaluation & Multi-Paper Analysis:** Implements standalone evaluation metrics (`Recall@K`, `MRR`, graded relevance), a Retrieval Lab comparing BM25, semantic, hybrid RRF, and reranked stages, and bounded multi-paper comparison with page-level citations.
- **Verification:** FastAPI backend paired with a **React 19 / Vite 8** frontend and covered by **370 passing backend `pytest` tests** (`1` skipped).

</td>
<td width="42%" valign="top">

**Stack**

| Layer | Technology |
| --- | --- |
| **API** | Python, FastAPI, Uvicorn, Pydantic |
| **Retrieval** | Custom BM25, NumPy `VectorStore`, RRF |
| **Local ML** | ONNX Runtime, HF Tokenizers |
| **Local LLM** | Ollama (`qwen2.5:3b`) |
| **Storage** | SQLite, persistent `.npy` arrays |
| **Parsing** | `pypdf`, SHA-256 deduplication |
| **Frontend** | React 19, Vite 8, JavaScript, CSS |
| **Testing** | `pytest` (370 passed, 1 skipped) |

<br />

**Pipeline Flow**

```text
PDF Upload (SHA-256 check)
  -> Page-aware chunking + SQLite / .npy store
  -> BM25 + Semantic VectorStore (RRF fusion)
  -> ONNX Cross-Encoder Reranking
  -> Local Ollama LLM + Citation Sanitizer
```

<br />

<a href="https://github.com/tanguturi-b/RAG-Research-Assistant">
  <img src="https://img.shields.io/badge/Inspect%20Source-RAG--Research--Assistant-1f6feb?style=flat-square&logo=github&logoColor=white" alt="Inspect RAG-Research-Assistant source code" />
</a>

</td>
</tr>
</table>

---

## Selected Projects

### Full-Stack & AI Applications

<table>
<tr>
<td width="50%" valign="top">

#### [NoteWise](https://github.com/tanguturi-b/notewise) &nbsp;<sub>`★ 1`</sub>

Full-stack multi-user note-taking web application with authentication, soft-delete workflows, and integrated LLM chat/summarization.

- **Security & Data Scoping:** Session authentication via **Flask-Login**, **Werkzeug** password hashing, **Flask-WTF CSRF protection**, and user-scoped SQLAlchemy queries across `User`, `Note`, and `ChatHistory` models.
- **Core Workflows:** Notes CRUD, favorites, archive/trash soft deletes, calendar view, and real-time search.
- **AI Integration:** Conversational assistant powered by **Groq API (`Llama 3.3 70B`)**.

<sub>**Stack:** Python · Flask · SQLAlchemy · Flask-Login · Flask-WTF · SQLite / PostgreSQL · Jinja2 · Groq API · Gunicorn</sub>

<br />

<a href="https://github.com/tanguturi-b/notewise">
  <img src="https://img.shields.io/badge/Repository-notewise-30363d?style=flat-square&logo=github&logoColor=58a6ff" alt="Open notewise repository" />
</a>

</td>
<td width="50%" valign="top">

#### [ExpenseTrack](https://github.com/tanguturi-b/expensetrack)

Full-stack personal expense tracker combining a RESTful Flask API, normalized relational schema, and an interactive single-page dashboard.

- **Backend & Schema:** Normalized `Users -> Categories -> Transactions` schema using **SQLAlchemy**, **Bearer token authentication**, and SQL aggregation endpoints (`GROUP BY`, `SUM`) with date filtering.
- **Frontend & Security:** Vanilla JavaScript SPA with **Chart.js** category/monthly visualizations, client-side XSS sanitization, `sessionStorage` token handling, and safe API error mapping.
- **Deployment Ready:** Configured for local **SQLite** and production **PostgreSQL** via environment variables.

<sub>**Stack:** Python · Flask · SQLAlchemy · REST API · SQLite / PostgreSQL · JavaScript · Chart.js · CSS · Gunicorn</sub>

<br />

<a href="https://github.com/tanguturi-b/expensetrack">
  <img src="https://img.shields.io/badge/Repository-expensetrack-30363d?style=flat-square&logo=github&logoColor=58a6ff" alt="Open expensetrack repository" />
</a>

</td>
</tr>
</table>

### Foundational Python Utilities

| Project | Description | Key Implementation Details | Stack |
| --- | --- | --- | --- |
| **[Contact Book](https://github.com/tanguturi-b/contact-book)** | Menu-driven CLI contact manager | CRUD operations, duplicate checks, 10-digit phone validation, JSON persistence | Python · JSON |
| **[TODO List Manager](https://github.com/tanguturi-b/Todo-List-Manager)** | Command-line task manager | Task CRUD, completion toggling, input validation, CSV persistence | Python · CSV |
| **[Expense Tracker CLI](https://github.com/tanguturi-b/expense-tracker)** | Lightweight CLI expense recorder | Menu-driven entry, tabular listing, cumulative total calculation | Python |
| **[Student Grade Calculator](https://github.com/tanguturi-b/student-grade-calculator)** | Console grade computation utility | Total marks, average score, grade assignment, pass/fail output | Python |

---

## Technical Skills

<sub>Listed technologies reflect code and dependencies present across the public repositories above.</sub>

<table>
<tr>
<td width="24%"><strong>Programming Languages</strong></td>
<td>
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=111111" alt="JavaScript" />
  <img src="https://img.shields.io/badge/SQL-336791?style=flat-square&logoColor=white" alt="SQL" />
  <img src="https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white" alt="HTML5" />
  <img src="https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white" alt="CSS3" />
</td>
</tr>
<tr>
<td><strong>Backend Development</strong></td>
<td>
  <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI" />
  <img src="https://img.shields.io/badge/Flask-161b22?style=flat-square&logo=flask&logoColor=white" alt="Flask" />
  <img src="https://img.shields.io/badge/Uvicorn-30363d?style=flat-square&logoColor=58a6ff" alt="Uvicorn" />
  <img src="https://img.shields.io/badge/Pydantic-E92063?style=flat-square&logo=pydantic&logoColor=white" alt="Pydantic" />
  <img src="https://img.shields.io/badge/SQLAlchemy-D71F00?style=flat-square&logo=sqlalchemy&logoColor=white" alt="SQLAlchemy" />
  <img src="https://img.shields.io/badge/Gunicorn-499848?style=flat-square&logo=gunicorn&logoColor=white" alt="Gunicorn" />
</td>
</tr>
<tr>
<td><strong>Frontend Development</strong></td>
<td>
  <img src="https://img.shields.io/badge/React%2019-20232A?style=flat-square&logo=react&logoColor=61DAFB" alt="React 19" />
  <img src="https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white" alt="Vite" />
  <img src="https://img.shields.io/badge/Jinja2-B41717?style=flat-square&logo=jinja&logoColor=white" alt="Jinja2" />
  <img src="https://img.shields.io/badge/Chart.js-FF6384?style=flat-square&logo=chartdotjs&logoColor=white" alt="Chart.js" />
</td>
</tr>
<tr>
<td><strong>AI & Machine Learning</strong></td>
<td>
  <img src="https://img.shields.io/badge/ONNX%20Runtime-005CED?style=flat-square&logo=onnx&logoColor=white" alt="ONNX Runtime" />
  <img src="https://img.shields.io/badge/HF%20Tokenizers-FFD21E?style=flat-square&logo=huggingface&logoColor=111111" alt="HuggingFace Tokenizers" />
  <img src="https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white" alt="NumPy" />
  <img src="https://img.shields.io/badge/Ollama-161b22?style=flat-square&logoColor=f0f6fc" alt="Ollama" />
  <img src="https://img.shields.io/badge/Groq%20API-F55036?style=flat-square&logoColor=white" alt="Groq API" />
  <img src="https://img.shields.io/badge/RAG%20%2F%20BM25%20%2F%20RRF-1f6feb?style=flat-square&logoColor=white" alt="RAG, BM25, and RRF Retrieval" />
</td>
</tr>
<tr>
<td><strong>Databases</strong></td>
<td>
  <img src="https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white" alt="SQLite" />
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL" />
</td>
</tr>
<tr>
<td><strong>Development & Testing</strong></td>
<td>
  <img src="https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white" alt="Git" />
  <img src="https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white" alt="GitHub" />
  <img src="https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white" alt="pytest" />
  <img src="https://img.shields.io/badge/VS%20Code-007ACC?style=flat-square&logo=visualstudiocode&logoColor=white" alt="VS Code" />
</td>
</tr>
</table>

---

## GitHub Activity

<sub>Self-hosted metrics generated daily by GitHub Actions inside this repository (auto-switches for light/dark mode).</sub>

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./metrics.dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./metrics.light.svg">
  <img alt="Tanguturi B GitHub metrics: overview, contribution calendar, languages, and recent repositories" src="./metrics.dark.svg" width="820" />
</picture>

<br /><br />

<img src="https://streak-stats.demolab.com/?user=tanguturi-b&theme=github-dark-blue&hide_border=true&background=0D1117&ring=58A6FF&fire=58A6FF&currStreakLabel=58A6FF" alt="Tanguturi B GitHub contribution streak" width="440" />

</div>

<sub>Full commit history and public repositories are available at <a href="https://github.com/tanguturi-b?tab=repositories">github.com/tanguturi-b</a>.</sub>
