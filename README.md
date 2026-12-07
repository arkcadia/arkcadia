<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:7F00FF,50:00D4FF,100:00FF87&height=210&section=header&text=Valentin%20Bort-Esgueva&fontSize=38&fontColor=FFFFFF&animation=twinkling&fontAlignY=38&desc=AI%20Engineering%20%E2%80%A2%20Local-First%20Agents%20%E2%80%A2%20RAG%20%E2%80%A2%20Evals%20%E2%80%A2%20Systems&descAlignY=58&descSize=17" width="100%" />

<a href="https://git.io/typing-svg">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=20&duration=3000&pause=900&color=00E5FF&center=true&vCenter=true&width=900&lines=Building+guardrailed%2C+local-first+AI+systems;LangGraph+%E2%80%A2+FastMCP+%E2%80%A2+RAG+%E2%80%A2+LLM+Evals;Python+%26+C%2B%2B+%E2%80%A2+FastAPI+%E2%80%A2+PostgreSQL%2Fpgvector;Shipping+AI+pipelines+with+real+tests+%26+benchmarks" alt="Typing SVG" />
</a>

<br/>

<a href="https://www.linkedin.com/in/valentin-bort-esgueva">
  <img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" />
</a>
<a href="mailto:vbortesgueva@gmail.com">
  <img src="https://img.shields.io/badge/Email-Contact-7F00FF?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" />
</a>
<img src="https://img.shields.io/static/v1?label=Toulouse%2C+France&message=FR+%E2%80%A2+EN+%E2%80%A2+ES&color=00B8D9&labelColor=0D1117&style=for-the-badge" alt="Toulouse, France — FR, EN, ES" />

</div>

---

## `> whoami`

```text
┌──(valentin@arkcadia)-[~]
└─$ cat profile.txt

Name      : Valentin Bort-Esgueva
Role      : AI Engineering / MSc CS Student @ Epitech Toulouse
Focus     : Local-first LLM Agents • MCP Servers • RAG & Evaluation Systems
Edge      : Systems Programming (C++ / Linux) applied to reliable AI pipelines
Languages : French • English • Spanish
```

I build **local-first, guardrailed AI systems** backed by real software engineering: strict schemas, read-only SQL & SSRF protections, deterministic + LLM-as-a-Judge regression suites, and clean data pipelines. My background in **C++ and Linux systems programming** shapes how I engineer reliable AI software from data ingestion through evaluation.

---

## Featured Projects

<table>
<tr>
<td width="50%" valign="top">

### AI Supply Chain Copilot
**Local-first agentic analytics & decision-support platform** running on Docker Compose + Ollama with zero external API keys.

- **Agent & Tools:** LangGraph `StateGraph` behind a 7-endpoint FastAPI gateway connected to a 4-tool **FastMCP** server (`query_sql`, `search_docs`, `predict_delay`, `simulate`).
- **RAG + Tabular ML:** PostgreSQL 16 + `pgvector` (HNSW cosine search over 384-dim embeddings) + **XGBoost + TreeSHAP** (top-5 risk drivers) tracked in MLflow (`ROC-AUC > 0.78`).
- **Guardrails & CI:** Two-layer read-only SQL (`sqlglot` AST allowlist + Postgres `readonly_user` with 5s timeout), **42 pytest tests** (including adversarial SQL payloads), and an **18-case eval benchmark** in GitHub Actions.

<a href="https://github.com/arkcadia/AI-Supply-Chain-Copilot">
  <img src="https://img.shields.io/badge/View%20Repo-0D1117?style=for-the-badge&logo=github&logoColor=white" alt="AI Supply Chain Copilot Repo" />
</a>

</td>
<td width="50%" valign="top">

### DocGuard AI
**Local CLI regression-testing engine for RAG AI assistants** that separates real regressions from legitimate documentation changes.

- **Hybrid Evaluation:** Deterministic assertions (`p50`/`p95` latency, citations, keywords, regex) + **LLM-as-a-Judge** (`Ollama qwen2.5:7b` or offline fake judge).
- **Regression vs. Evolution:** Baseline comparator flags `TRUE_REGRESSION` vs. `DOC_EVOLUTION` via `source_revision` tracking, paired with a Git/Markdown-diff test proposal generator.
- **Hardened & Verified:** SSRF-hardened HTTP client, 6 fault-injection modes in the FastAPI demo server, `pytest`, `ruff`, and `mypy --strict`.

<a href="https://github.com/arkcadia/dogward">
  <img src="https://img.shields.io/badge/View%20Repo-0D1117?style=for-the-badge&logo=github&logoColor=white" alt="DocGuard AI Repo" />
</a>

</td>
</tr>

<tr>
<td width="50%" valign="top">

### LogInsight
**Local log investigation & observability tool** built with a C++20 CLI and Qt 6 desktop app, packaged as an Ubuntu `.deb` release.

- **High-Volume Parsing:** Processes multi-service batches up to **128 files / 200,000 lines** with exact `trace_id` / `request_id` correlation, session baseline diffs, and up to 16 burst-alert rules.
- **Scale & Live Tail:** Temporary SQLite index for paginated large-log browsing and 5,000-line live file tailing with Unix truncation/rotation handling.

<a href="https://github.com/arkcadia/LogInsight">
  <img src="https://img.shields.io/badge/View%20Repo-0D1117?style=for-the-badge&logo=github&logoColor=white" alt="LogInsight Repo" />
</a>

</td>
<td width="50%" valign="top">

### Zappy
**Networked multi-agent simulation** in C++23 where autonomous agents survive, coordinate, and evolve in a shared world.

- **Multi-Agent Coordination:** Autonomous C++23 clients using role-based state machines (Pioneer, Leader, Worker, Ritualist), leader election, directional broadcasts, and shared rally points.
- **Systems & Visualization:** Non-blocking TCP/`poll` simulation server paired with real-time 2D and 3D `raylib` viewers and a graphical JSON-configured launcher.

<a href="https://github.com/arkcadia/Zappy">
  <img src="https://img.shields.io/badge/View%20Repo-0D1117?style=for-the-badge&logo=github&logoColor=white" alt="Zappy Repo" />
</a>

</td>
</tr>
</table>

---

## Experience & Background

- **Software & Data Pipeline Intern @ SPHEREA** *(Sep 2025 – Dec 2025 · Toulouse)*  
  Built a C++ multi-format conversion pipeline from scratch for a storage-system redesign (handling exports up to ~1,000 files into validated JSON with cross-file dependency resolution) and automated Python regression tests to verify conversion accuracy.
- **MSc Computer Science @ Epitech Toulouse** *(2024 – 2029 · 3rd Year)*  
  Project-driven systems and AI engineering curriculum, frequent hackathon builder.
- **Certification:** AWS Academy Graduate — Microservices and CI/CD Pipeline Builder.

---

## Tech Stack

<div align="center">

**AI, Agents & ML**

<img src="https://img.shields.io/badge/LangGraph-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white" />
<img src="https://img.shields.io/badge/FastMCP-7F00FF?style=for-the-badge&logo=modelcontextprotocol&logoColor=white" />
<img src="https://img.shields.io/badge/Ollama-0D1117?style=for-the-badge&logo=ollama&logoColor=white" />
<img src="https://img.shields.io/badge/RAG_%26_pgvector-336791?style=for-the-badge&logo=postgresql&logoColor=white" />
<img src="https://img.shields.io/badge/XGBoost_%26_SHAP-00B8D9?style=for-the-badge&logo=python&logoColor=white" />
<img src="https://img.shields.io/badge/MLflow-0194E2?style=for-the-badge&logo=mlflow&logoColor=white" />
<img src="https://img.shields.io/badge/Pydantic_v2-E92063?style=for-the-badge&logo=pydantic&logoColor=white" />
<img src="https://img.shields.io/static/v1?label=&message=pytest+%E2%80%A2+ruff+%E2%80%A2+mypy&color=0A9EDC&style=for-the-badge&logo=pytest&logoColor=white" />

<br/>

**Core Languages, Backend & Systems**

<img src="https://skillicons.dev/icons?i=python,cpp,fastapi,postgres,sqlite,docker,aws,linux&theme=dark" alt="Core languages and backend" />

<br/>

**Tooling & Environment**

<img src="https://skillicons.dev/icons?i=git,github,githubactions,cmake,qt,bash,vscode,neovim&theme=dark" alt="Tooling and environment" />

</div>

---

## Current Focus

```python
from dataclasses import dataclass, field


@dataclass(frozen=True)
class CurrentFocus:
    building: list[str] = field(default_factory=lambda: [
        "Local-first LLM agents & FastMCP tool servers",
        "Deterministic + LLM-as-a-Judge RAG evaluation pipelines",
        "Guardrailed Text-to-SQL & production AI backends (FastAPI + pgvector)",
        "Private, local-first AI workflows powered by Ollama & Docker",
    ])
    open_to: str = "AI Engineering / Applied AI internships"
```

---

## GitHub Activity

<div align="center">

<img src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=arkcadia&theme=tokyonight" width="100%" alt="GitHub contribution activity" />

<br/><br/>

<img width="49%" src="https://github-profile-summary-cards.vercel.app/api/cards/stats?username=arkcadia&theme=tokyonight" alt="GitHub stats" />
<img width="49%" src="https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=arkcadia&theme=tokyonight" alt="Repos per language" />

</div>

---

<div align="center">

### Let's Build Reliable AI Systems

<a href="https://www.linkedin.com/in/valentin-bort-esgueva">
  <img src="https://img.shields.io/badge/LinkedIn-Valentin%20Bort--Esgueva-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" />
</a>
<a href="mailto:vbortesgueva@gmail.com">
  <img src="https://img.shields.io/badge/Email-vbortesgueva%40gmail.com-7F00FF?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" />
</a>

<br/><br/>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:00FF87,50:00D4FF,100:7F00FF&height=110&section=footer" width="100%" />

</div>
