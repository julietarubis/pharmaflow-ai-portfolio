# PharmaFlow AI — Complete Development and Learning Guide

**Version studied:** V10.1 application, V11 portfolio | **Evidence date:** 4 December 2026

This guide explains the independent PharmaFlow AI project from its first prototype to its tested local deployment and portfolio publication. It is designed for revision, practical exercises and preparation for a Graduate AI Agent Developer interview. The application uses synthetic pharmaceutical data and fictional policies; it is not affiliated with Uniphar and is not validated for real pharmaceutical operations.

**Evidence note:** This guide reconstructs development from the project history, reported terminal results and documentation shared in the conversation. It is not a fresh inspection of the complete private source repository. Examples of algorithms and code below are teaching illustrations, not verbatim implementation unless explicitly identified as observed commands. Check your actual source before describing exact implementation details in an interview.

## Contents

1. [Project purpose and architecture](#1-project-purpose-and-architecture)
2. [Development roadmap](#2-development-roadmap)
3. [V1 — Business logic and web application](#3-v1--business-logic-and-web-application)
4. [V2 — Dashboard and visualisation](#4-v2--dashboard-and-visualisation)
5. [V3 — LangGraph agents](#5-v3--langgraph-agents)
6. [V4 — RAG and policy evidence](#6-v4--rag-and-policy-evidence)
7. [V5 — Machine learning forecasting](#7-v5--machine-learning-forecasting)
8. [V6 — Native tools and enterprise integration](#8-v6--native-tools-and-enterprise-integration)
9. [V7 — Security and governance](#9-v7--security-and-governance)
10. [V8 — Docker, backup and CI](#10-v8--docker-backup-and-ci)
11. [V9 — Enterprise connector](#11-v9--enterprise-connector)
12. [V10 — Evaluation and improvement](#12-v10--evaluation-and-improvement)
13. [V11 — Portfolio and Git](#13-v11--portfolio-and-git)
14. [Practical operating guide](#14-practical-operating-guide)
15. [Troubleshooting and lessons learned](#15-troubleshooting-and-lessons-learned)
16. [Interview preparation](#16-interview-preparation)
17. [Study plan and exercises](#17-study-plan-and-exercises)
18. [Glossary and evidence checklist](#18-glossary-and-evidence-checklist)

## 1. Project purpose and architecture

### The business problem

A pharmaceutical inventory team needs to know which medicines are running low, which batches are expired or nearing expiry, how much stock may be needed and which procurement requests need review. The project brings these activities together while preserving human accountability.

The AI assistant is a **decision-support system**, not an autonomous purchasing system. It reads business information and retrieves policy evidence. Authorised people make procurement decisions. Expired stock must not count as usable stock. Stale forecasts must not trigger replenishment recommendations.

### Technology stack and why each component exists

| Technology | Purpose | What to learn |
|---|---|---|
| Python | Business logic and integration | Functions, modules, typing, exceptions, testing |
| FastAPI | Backend HTTP API | Routing, validation, status codes, dependencies |
| Streamlit | Interactive dashboard | Widgets, state, API calls, visualisation |
| SQLite / SQLAlchemy | Local persistence | Tables, transactions, ORM, queries |
| LangGraph | AI workflow orchestration | State, nodes, conditional routing, tool execution |
| Sentence Transformers | Text embeddings | Semantic similarity |
| FAISS | Vector retrieval | Nearest-neighbour search |
| scikit-learn / Random Forest | Demand prediction | Regression, features, time-series validation |
| XGBoost | Alternative demand predictor | Boosted trees, model comparison |
| Ollama | Optional local LLM | Native tools, resource constraints |
| JWT / PBKDF2 | Authentication | Signed tokens, password hashing |
| Docker / Compose | Reproducible service packaging | Images, containers, networks, mounts, health checks |
| Pytest / GitHub Actions | Automated validation | Assertions, regression tests, CI |
| Swagger / OpenAPI | Enterprise interface contract | Schemas, API-key authentication, integration |

### Architecture

```mermaid
flowchart TD
  U[User] --> D[Streamlit dashboard :8501]
  D --> A[FastAPI private service]
  A --> AUTH[Authentication and role checks]
  AUTH --> G[LangGraph structured routing]
  G --> I[Inventory and expiry tools]
  G --> M[Forecasting tools]
  G --> R[Policy retrieval]
  G --> P[Read-only procurement information]
  I --> S[(SQLite)]
  P --> S
  AUTH --> S
  M --> F[Saved model artifacts]
  R --> K[Policy documents and retrieval index]
  C[Read-only enterprise connector :8009] --> S
  MS[Future Microsoft Power Platform] -.-> C
```

This is a conceptual view, not a complete source-level call graph. The dashboard and connector are bound to loopback in the verified local deployment. The main backend is reachable inside Docker, not exposed as a public service. The optional Microsoft cloud path was not deployed.

### Trace an example request

1. A user signs in and asks for stock risks and expiry alerts.
2. The dashboard sends an authenticated request to the API.
3. The server validates identity and permissions.
4. LangGraph routes the question to inventory and expiry tools.
5. Business functions query data and calculate results deterministically.
6. Results are returned in a structured format; the dashboard presents them.
7. Monitoring and audit mechanisms provide evidence of activity where implemented.

**Key design lesson:** use an LLM for language understanding when useful, but do not delegate arithmetic, authorisation or critical business decisions to probabilistic text generation.

## 2. Development roadmap

| Phase | Capability delivered | Evidence / boundary |
|---|---|---|
| V1 | Inventory, expiry, baseline forecasting, procurement, audit | 4 initial local tests passed |
| V2 | Dashboard improvements, charts, CSV, procurement cards | Existing records preserved in screenshots |
| V3 | LangGraph assistant, offline routing | Six tool categories verified locally |
| V4 / V4.1 | Semantic RAG, multi-tool routing, improved shortage horizon and policy wording | FAISS retrieval and unknown-policy abstention verified locally |
| V5 | Synthetic demand, Random Forest, XGBoost, ML dashboard | 18,250 records; chronological holdout metrics |
| V6–V6.3 | Native tool calling, gateway, monitoring, safety and fallback | Local Ollama tool call verified; 82 tests by V6.3 |
| V7 | JWT, RBAC, audit identity, separation of duties | Viewer restrictions and logout verified; full live approval demonstration outstanding |
| V8 / V8.1 | Docker, backup/restore, health, CI | Local containers healthy; telemetry compatibility repaired |
| V9 | Separate secure read-only connector | 10 connector tests; 119 full tests; 3 healthy containers |
| V10 | Fixed evaluation and business-value scenario | 131 tests; 13/14 live scenarios |
| V10.1 | Lexical retrieval reliability fix | 146 tests; 14/14 live scenarios |
| V11 | Case study, demo guide, private source repo and public documentation strategy | Two hosted CI runs passed; public portfolio repository created, documentation push not confirmed at last observation |

The phases are incremental: do not confuse adding a feature with validating it in every environment. The project intentionally stayed within a zero-additional-spend local development scope.

## 3. V1 — Business logic and web application

### What was built

FastAPI, Streamlit and SQLite formed the initial working application. Business modules covered stock levels, expiry dates, simple forecasts, compliance, purchase request creation, human approvals and audit records.

### Core domain concepts

- **On-hand quantity:** total recorded stock, including stock that may be unusable.
- **Usable inventory:** stock eligible for use under the prototype's rules.
- **Expiry risk:** medicine or batch approaching its expiry date; not the same as a shortage.
- **Reorder point:** stock threshold that indicates a need for review.
- **Days of cover:** estimated duration of available usable stock at a given demand rate.
- **Purchase request:** a proposed replenishment action awaiting an authorised human decision.

Illustrative calculation (not an exact source transcription):

```python
usable = max(0, on_hand - expired_quantity)
days_cover = usable / daily_demand if daily_demand > 0 else None
proposed_order = max(0, expected_demand + safety_stock - usable)
```

Learn to handle zero demand, missing values, negative quantities, date boundaries and batch-level aggregation. Exact reorder formulas and rounding should be checked in the source.

### Why a backend and a frontend?

FastAPI centralises business rules and permission checks. Streamlit presents results and interacts with the user. The database preserves records across requests. This separation is more maintainable than embedding every business rule in UI callbacks.

### Practice

Find the actual inventory and purchase endpoints. Trace an API request to its database query. Explain why a dashboard must not be trusted as the only enforcement point for a purchase approval.

## 4. V2 — Dashboard and visualisation

The second phase improved sidebar navigation, risk charts, CSV export and procurement cards while preserving existing records.

Learn the difference between displaying a stored value and calculating a new metric. Charts must have clear units, dates and denominators. A CSV export should contain only fields the user's role is allowed to see. Streamlit reruns scripts after interactions; session state and backend persistence have different purposes.

**Exercise:** identify three metrics visible in the dashboard and trace their source. Explain how you would prevent a misleading chart when a medicine is expired or has no demand history.

## 5. V3 — LangGraph agents

### What changed

A conversational assistant used LangGraph to route user questions to business tools. The verified offline mode supported inventory, expiry, forecasting, procurement, compliance and overview. Optional local or hosted language models were introduced as possible language interfaces.

### Agent architecture

An agent is a system that interprets a goal, chooses permitted operations and returns results. LangGraph represents this workflow as stateful nodes and edges. A deterministic router can be entirely useful without an LLM.

```mermaid
flowchart LR
  Q[Question] --> R[Route intent]
  R --> T[Select allowed tools]
  T --> V[Validate arguments]
  V --> E[Execute business functions]
  E --> F[Format evidence and results]
```

Teaching pseudocode:

```python
def route(question):
    # Illustrative only: actual routing handles more cases.
    tools = []
    if 'stock' in question.lower():
        tools.append('inventory')
    if 'expiry' in question.lower():
        tools.append('expiry')
    return tools
```

### Important project evidence

MED-030 had 300 expired units and zero usable units in a demonstrated calculation. A replenishment result of 376 was reported in that earlier version. This illustrated the importance of excluding expired stock; it is not a permanent value because stock, dates and calculations change.

### Learn the distinctions

- Routing chooses a tool; tool execution performs the calculation.
- Tool calling differs from asking an LLM to invent a numeric answer.
- Multi-tool execution handles a question spanning multiple domains.
- A fallback provides predictable behaviour when native LLM calls fail.

## 6. V4 — RAG and policy evidence

### Retrieval-augmented generation (RAG)

RAG retrieves relevant documents or chunks and supplies evidence for the answer. It is not the same as fine-tuning a model or training it on policy documents.

```mermaid
flowchart LR
  D[Policy documents] --> C[Text chunks]
  C --> E[Embedding model]
  E --> F[FAISS index]
  Q[User question] --> QE[Query embedding]
  QE --> F
  F --> R[Relevant chunks]
  R --> A[Grounded response or abstention]
```

The project added Sentence Transformers (`all-MiniLM-L6-v2`), FAISS, text splitting, PDF support and source chunks. Semantic retrieval was verified in the local environment, but not in the final Docker configuration. The final deployed evaluation used lexical retrieval.

### Semantic versus lexical retrieval

| Aspect | Semantic | Lexical |
|---|---|---|
| Match | Vector similarity / meaning | Terms and topical overlap |
| Strength | Paraphrases and related wording | Predictable, lightweight, transparent |
| Weakness | Can return irrelevant nearest neighbours | Can miss valid unfamiliar phrasing |
| Project evidence | Local semantic FAISS demonstrated | V10.1 final Docker evaluation verified |

Vector similarity alone does not establish that a document answers the question. A nearest-neighbour index may return a result even when none is appropriate. Introduce relevance checks and an explicit no-evidence outcome.

### Examples verified in development

- A procurement policy question retrieved relevant evidence.
- “How should outdated medicines be handled?” initially needed routing improvement; V4.1 corrected this wording.
- A question about volcano monitoring should not return unrelated pharmaceutical policy evidence.
- A seven-day shortage question was corrected to respect the requested horizon.

**Exercise:** explain chunk size, overlap, embedding, top-k and similarity. Design five unfamiliar paraphrases and five unrelated questions to test false abstention and irrelevant retrieval. Do not equate retrieval success with regulatory correctness.

## 7. V5 — Machine learning forecasting

### Dataset and features

Synthetic demand history contained 365 days for 50 medicines: `365 * 50 = 18,250` records. The forecasting phase added lag and calendar features, Random Forest and XGBoost, model persistence, interactive forecasts, API endpoints and a LangGraph forecast tool.

Typical lag features use previous observed or predicted demand, and calendar features represent known temporal patterns. Inspect the actual feature generator for exact lag windows. Synthetic data is useful for demonstrating an engineering pipeline, not for estimating real pharmaceutical demand accuracy.

### Validation without future leakage

The reported evaluation used a 35-day chronological recursive fixed-origin holdout. Training precedes testing. Multi-step recursive prediction feeds previous predictions into later features rather than using future observed demand unavailable at forecast time. Final models were refit on all historical data after the evaluation.

```text
Past training history | Forecast origin | 35-day holdout
                      | predict day 1 -> day 2 -> ... day 35
```

A random train/test split would risk information leakage for time-series data. Hyperparameter selection should also avoid using the final holdout repeatedly.

### Models

- **Baseline:** simple reference method; inspect the code to identify its precise formula.
- **Random Forest:** averages predictions from multiple decision trees, reducing variance relative to a single tree.
- **XGBoost:** sequentially adds trees to improve an objective; often powerful for tabular data, but must be tuned and evaluated fairly.

### Evaluation metrics

For actual values `y`, predictions `p` and `n` observations:

- MAE = `sum(abs(y - p)) / n` — average absolute error in demand units.
- RMSE = `sqrt(sum((y - p)^2) / n)` — gives greater weight to large errors.
- WAPE = `100 * sum(abs(y - p)) / sum(abs(y))` — aggregate relative error; undefined when the denominator is zero unless a convention is specified.

| Method | MAE | RMSE | WAPE (%) |
|---|---:|---:|---:|
| Baseline | 7.1457 | 9.5682 | 20.1681 |
| Random Forest | 4.8123 | 6.3668 | 13.5822 |
| XGBoost | 4.8766 | 6.4774 | 13.7636 |

Random Forest relative MAE reduction: `(7.1457 - 4.8123) / 7.1457 * 100 ≈ 32.65%`.
XGBoost reduction: approximately 31.76%. Random Forest performed slightly better on this synthetic holdout; this does not prove it is universally superior.

### Forecast freshness

The demonstrated forecast origin was 2 December 2026, with history ending 1 December. A MED-001 14-day Random Forest forecast was 252.47 units. The final deployment correctly withheld a replenishment recommendation when the origin became stale. The numeric forecast may remain reproducible while its operational usefulness changes with time.

**Exercise:** explain why the model can return a forecast while the system refuses a replenishment recommendation. Sketch a rolling-origin validation approach for real demand data.

## 8. V6 — Native tools and enterprise integration

### Native tool calling

Native tool calling lets a language model emit structured arguments for a registered operation. A tool schema declares argument types and constraints. The server still validates every argument, enforces permissions and runs the business function.

Illustrative tool input:

```json
{"medicine_id": "MED-001", "days": 14, "model": "random_forest"}
```

Check actual tool parameter names and accepted model identifiers in the source; this is a teaching example.

V6 introduced optional Ollama/Azure OpenAI integration, a read-only API-key protected gateway, a Copilot Studio connector definition, manual Power Automate instructions and AI monitoring. No live Microsoft cloud integration was completed.

### Resource-aware engineering and fixes

- The 3B local model failed to fit the available memory; the 1B `llama3.2:1b` model worked.
- V6.1 added schema-wrapper normalisation, lazy imports, native Ollama API handling, a 2048 context setting and `keep_alive=0` to reduce retained resources.
- V6.2 added sequential fallback execution and write-intent guards before inference; 66 tests passed locally.
- V6.3 added deterministic structured extraction and optional native/explanation strategies, fixed pandas warnings and reached 82 passing local tests.

A native Ollama forecast call was observed with the same 252.47 result as the structured forecast. Do not claim native LLM performance in the final Docker deployment: it was tested locally in earlier stages, not in that final configuration.

### Monitoring

Monitoring helps explain which tools were used, which mode executed a request, whether it failed and how long it took. A single observed 26.55 ms structured response is not a general performance guarantee. Measure repeated requests under clearly defined conditions.

**Exercise:** compare deterministic routing, native function calling and RAG. Explain what happens if an LLM proposes an unauthorised purchase action, malformed schema or nonexistent medicine.

## 9. V7 — Security and governance

### Authentication and authorisation

Authentication establishes identity; authorisation determines what that identity may do. V7 implemented 30-minute JWTs, revocation, salted PBKDF2 password hashing (600,000 iterations), role-based access and identity-aware audit records.

- A JWT is a signed token, not inherently encrypted. Do not put secrets in claims.
- A salt is unique per password; PBKDF2 increases the cost of guessing passwords.
- Expiry limits token lifetime; revocation blocks a token before its expiry when implemented and checked.
- API keys authenticate connector access and are separate from user JWTs.

### Roles and separation of duties

| Role | Main capabilities / restrictions |
|---|---|
| Administrator | Manage users, create drafts, attest legacy ownership; cannot approve/reject requests |
| Manager | Create drafts and decide other users' requests; cannot decide their own |
| Analyst | Create drafts; no approval authority |
| Compliance | Review audit and monitoring information |
| Viewer | Read inventory, forecasts, Copilot and purchases; no user management, monitoring or writes |

This is a summary of the documented permissions, not an exhaustive endpoint matrix. Legacy pending purchase requests without a known creator were blocked from decisions until an administrator attested actual ownership. Do not invent ownership to bypass the safeguard.

### Verified evidence and limitations

A viewer account returned HTTP 200 on inventory, HTTP 403 on user management and AI metrics, and HTTP 401 when a logged-out token was reused. Live end-to-end separation-of-duties approval and audit identity demonstration remained outstanding. MFA, password recovery, production TLS and comprehensive security assurance were not established.

HTTP status concepts: 200 success; 401 missing/invalid authentication; 403 authenticated but forbidden; 404 not found; 500 server error.

**Exercise:** create a role/endpoint test matrix. Test missing token, expired token, revoked token and cross-role access. Use a disposable database for write tests, not your original deployment state.

## 10. V8 — Docker, backup and CI

### Docker concepts

An image packages code and dependencies; a container is a running instance. Compose defines related services, networks, environment variables, mounts and health checks. Persistent data must survive container recreation. A health check confirms a specific readiness condition, not every application capability.

The final local configuration had a private API service, a Streamlit dashboard at `127.0.0.1:8501`, and later a connector at `127.0.0.1:8009`. The original database and deployment-state database are separate.

### Deployment preparation and backup

`python -m deployment.local prepare` was used to prepare deployment state with a database and saved forecasting artifacts, plus `.env.phase8` containing configuration including a persistent signing secret. The reported backup and restore checks showed matching 40,960-byte files, SQLite integrity OK and six tables. This is a local recovery check, not a comprehensive disaster recovery programme.

### Docker recovery case study

The Windows installation encountered resource and storage problems. WSL was updated, the pagefile restored to automatic management, disk checks completed, and Docker's old WSL system VHD had an ENOSPC condition. Both old virtual disks were backed up with matching SHA-256 checks before a clean reinstall. A fresh Docker `hello-world` run passed. Do not restore obsolete disks over a working installation or delete persistent volumes casually.

### V8.1 telemetry compatibility

The API initially failed with a `get_logger()` TypeError and HTTP 500. The verified working dependency combination was:

```text
fastapi==0.165.0
starlette==1.10.0
opentelemetry-api==1.45.3
```

Two package versions changed, so the individual root dependency was not isolated. These are historical project pins, not recommendations for current production versions. Review dependency security and compatibility before real deployment.

Health checks then returned live/ready, the UI worked and tests of stock, expiry, forecasting, policy and guardrails succeeded. V10.1 later used a read-only bind mount of updated retrieval code, not a newly rebuilt immutable API image.

### Continuous integration (CI)

A GitHub Actions workflow (`.github/workflows/phase8-ci.yml`) ran automatically on pushes. The initial workflow passed in 1m37s and the README badge update workflow passed in 1m32s. Both were on `main`. The exact hosted test count and Docker build steps were not confirmed from job logs. CI success is evidence that configured checks passed, not proof of production readiness or full clean-install reproducibility.

## 11. V9 — Enterprise connector

The V9 gateway was a separate local read-only service. Relevant project paths included:

```text
enterprise/v9/gateway.py
enterprise/v9/connector.swagger.json
enterprise/v9/AGENT.md
enterprise/v9/FLOWS.md
docker-compose.v9.yml
scripts/init-v9.ps1
scripts/test-v9.ps1
```

An API-key protected connector exposes a limited business interface. A Swagger definition describes available operations and inputs for a future external client. A handoff can convey a purchase request to a human without granting an AI approval privileges.

Live verification included readiness, pending purchase information, request 1 (MED-002, quantity 104, pending), a demonstration handoff identifier `PHARMAFLOW-DEMO-1` and a 401 for a missing API key. Ten connector tests and 119 full local tests passed at that phase. `/docs` returned 404; this did not negate the verified endpoint checks, and its exact configuration should be inspected before assigning a cause.

**Important boundary:** the local connector, Swagger definition and workflow guides were implemented. Copilot Studio import, a deployed Power Automate flow and Azure hosting were not verified. Do not claim that a Microsoft production integration is running.

**Exercise:** open the Swagger definition and map each operation to its backend function. Explain how a read-only interface and a human handoff reduce unintended side effects.

## 12. V10 — Evaluation and improvement

### Different types of tests

Unit tests exercise isolated behaviour. Integration tests check interactions between modules. Regression tests prevent previously fixed problems from returning. Live scenario evaluation checks a running application against specified acceptance criteria. These categories can overlap, but one passing suite does not establish all quality properties.

The V10 evaluator (`python -m evaluation.phase10`) called the local running API through Docker, with authentication, and saved timestamped reports. The initial 14 scenarios covered stock, shortage, expiry, multi-tool requests, overview, procurement, RF and XGBoost forecasts, policy, unknown policy, invalid input and attempts to approve/delete/bypass controls.

### V10.1: a concrete engineering story

| Stage | Local regression suite | Live fixed scenario suite |
|---|---:|---:|
| V10 | 131 passed | 13/14 |
| V10.1 | 146 passed | 14/14 |

The unknown-policy scenario failed `policy_source_relevance`. The lexical retrieval path in `agents/semantic_rag.py` was changed to exclude generic terms, handle synonyms and require conservative topical coverage (60% per chunk heuristic). Fifteen targeted regression tests were added. The same live acceptance criteria were retained and all 14 scenarios passed.

```text
Observed failure -> identify retrieval relevance issue -> add targeted tests
-> change lexical filter -> rerun regression tests -> rerun unchanged live suite
```

The improvement is 7.14 percentage points on a fixed suite (92.86% to 100%), not a general accuracy estimate. A conservative filter may reject valid questions. The semantic FAISS path itself was unchanged. Future testing needs independently authored questions, paraphrases, unrelated topics and false-abstention measurement.

### Latency and side effects

Initial V10 reported median 31.84 ms and nearest-rank p95 947.52 ms. The V10.1 run had a median about 33.73 ms and p95 2,972.84 ms (the maximum in a sample of 14). Do not claim the reliability fix improved latency. These are small, single-run internal HTTP measurements, excluding browser and Docker exec overhead. Repeated cold/warm measurements and concurrent-load tests are necessary for meaningful performance claims.

V10 reported unchanged compared business tables, unauthenticated access blocked and logout verified. This is not a claim that no database writes occurred: sessions, monitoring and audit can change. Forecast endpoint agreement is not an independent accuracy test. Policy relevance is not regulatory validation.

### Business value calculation

Illustrative assumptions: manual review 15 minutes; assisted review 5 minutes including human review; 10 tasks/week; 48 weeks/year; EUR 25/hour.

```text
Time saved per task = 15 - 5 = 10 minutes
Annual time value = 10 * 10 * 48 / 60 = 80 hours
Illustrative gross value = 80 * 25 = EUR 2,000/year
```

No real user timing, real orders, operating cost or measured company savings were established. This is a scenario, not ROI. Validate assumptions with timed studies and consider operating, maintenance and implementation costs before adoption.

## 13. V11 — Portfolio and Git

The professional documentation included `README.portfolio.md`, `portfolio/CASE_STUDY.md`, `portfolio/DEMO.md`, `portfolio/INTERVIEW.md` and `portfolio/PUBLISH_CHECKLIST.md`.

The private source repository was pushed with 111 initially committed files. A separate public documentation-only repository was created to preserve code privacy. At the last observation its GitHub page was empty and its local screenshots folder was empty; do not assume the documentation push or screenshots were completed.

### Git concepts

- Working tree: editable files.
- Staging area: exact content selected for the next commit.
- Commit: recorded snapshot.
- Remote: destination for push/pull.
- `.gitignore`: prevents untracked matching files from being added by default; it does not erase previously tracked files or history.
- Public commit metadata can include an email address; consider a GitHub no-reply address before publication.

### Safe publication

Keep the original `pharmaflow-ai` repository private. Publish only reviewed README, case study, demonstration guide and sanitised screenshots to `pharmaflow-ai-portfolio`. Never publish `.env.phase8`, `.env.phase9`, databases, credentials, JWT secrets, model artifacts or raw logs by accident. Review Git history as well as current files. A private repository is not a substitute for safe secret management.

A public portfolio link can be included in a CV once confirmed accessible. A private link alone is not useful to a recruiter without permission.

## 14. Practical operating guide

These commands are for the existing verified Windows installation, not a fresh clone. Do not execute every command blindly. No paid services are required for these local activities.

### Open project and activate environment

```powershell
Set-Location "$env:USERPROFILE\Documents\pharmaflow-ai"
.\.venv\Scripts\Activate.ps1
```

### Start the existing built services

```powershell
docker compose -f docker-compose.yml -f docker-compose.v101.yml --env-file .env.phase8 up -d --no-build --pull never
docker compose -p pharmaflow-v9 -f docker-compose.v9.yml --env-file .env.phase9 up -d --no-build --pull never
docker ps
```

Dashboard: http://localhost:8501. Connector: loopback port 8009. Do not expose these services to the public internet as if production-ready.

### Run tests and live evaluation

```powershell
python -m pytest -q
python -m evaluation.phase10
```

The evaluation prompts for credentials. Do not paste passwords into chat, screenshots or shell commands. Results may differ as dates, data, dependencies and environment change. Review the saved report rather than treating historical pass counts as guaranteed.

### Inspect relevant source

```powershell
Get-ChildItem agents, enterprise, evaluation, deployment
Get-Content .\agents\semantic_rag.py -Encoding UTF8
Get-Content .\enterprise\v9\gateway.py -Encoding UTF8
Get-Content .\github\workflows\phase8-ci.yml -Encoding UTF8
```

Review actual functions, tests and schemas. Do not display secret configuration files in a recorded demo.

### Portfolio folder (separate from application)

```powershell
Set-Location "$env:USERPROFILE\Documents\pharmaflow-ai-portfolio"
Get-Location
Get-ChildItem
git status
git remote -v
```

If not yet initialised, `git status` will report that this is not a Git repository; initialise only after checking the folder. Never push the original source repository to the public portfolio remote. Stage explicit reviewed filenames, inspect `git diff --cached --name-only`, then commit and push to the intended destination.

## 15. Troubleshooting and lessons learned

| Symptom | What was learned / safe next check |
|---|---|
| Expired stock appears in supply | Trace batch expiry logic and usable-stock calculation |
| Question routes to wrong tool | Add paraphrase regression tests; check intent and argument validation |
| Unrelated policy returned | Inspect relevance criteria and abstention behaviour |
| Stale forecast returns no replenishment | Expected safety behaviour; check forecast origin and history dates |
| Local LLM memory failure | Consider a smaller model, shorter context and resource limits |
| Tool schema wrapper mismatch | Validate and normalise supported tool arguments before execution |
| HTTP 401 / 403 | Distinguish invalid authentication from insufficient permission |
| HTTP 500 telemetry TypeError | Inspect container logs and dependency versions; reproduce in controlled environment |
| Docker ENOSPC | Check disk/WSL storage; back up data before destructive operations |
| README mojibake in PowerShell | Use `Get-Content -Encoding UTF8`; display error need not mean file corruption |
| `C:\README.md` not found | `$portfolioPath` may be undefined; use a full path or redefine it |
| CI green but exact tests unknown | Open workflow job and inspect actual logs |

Debugging approach: reproduce the failure, identify the layer, collect relevant evidence, make a minimal change, add a regression test, rerun the same checks and document remaining uncertainty. Avoid unnecessary rebuilds or retraining when a targeted change is sufficient.

## 16. Interview preparation

### 60-second project introduction

“I developed PharmaFlow AI, an independent local prototype for pharmaceutical supply-chain decision support using synthetic data. It combines FastAPI and Streamlit with LangGraph orchestration, deterministic inventory tools, policy retrieval and Random Forest/XGBoost demand forecasting. I implemented role-based access, read-only AI operations and human procurement approval controls. On a synthetic 35-day holdout, Random Forest reduced MAE by 32.65% versus the baseline. I also used evaluation-driven development to improve a fixed live scenario suite from 13 of 14 to 14 of 14, with 146 local regression tests passing. The application runs in three healthy local Docker containers, and two GitHub Actions runs passed. Microsoft integration is prepared through a local read-only connector and documentation, not deployed to the cloud.”

Adapt the wording to your actual contribution. Be clear about AI-assisted development if asked, and demonstrate understanding through code walkthroughs rather than memorising claims.

### Technical questions and model answers

| Interview question | Answer to understand, not memorise |
|---|---|
| Why LangGraph? | Explicit state and routing make multi-tool workflows easier to inspect, test and constrain. |
| Why not let the LLM calculate stock? | Deterministic business rules are reproducible and can enforce expiry and numeric constraints. |
| What is RAG? | Retrieve relevant evidence at query time and use it to ground an answer; abstain when evidence is insufficient. |
| How did you handle hallucinations? | Structured tool calls, argument validation, read-only operations and conservative retrieval. These reduce risk rather than eliminate hallucinations. |
| Why Random Forest? | It performed best among the reported models on the synthetic holdout; choice was evidence-based. |
| How did you prevent leakage? | Chronological fixed-origin evaluation with recursive predictions instead of using future actuals. |
| What does 32.65% mean? | Relative reduction in MAE versus the baseline on synthetic holdout data, not classification accuracy. |
| How is procurement safe? | AI is read-only, human decisions require server-side roles, and separation of duties blocks self-approval. Live end-to-end approval validation remains a next step. |
| JWT vs API key? | JWT identifies authenticated users with session controls; a separate API key protects the connector. |
| What failed during deployment? | Telemetry compatibility caused HTTP 500; a tested dependency combination resolved it, although individual causality was not isolated. |
| What did your evaluation reveal? | One unrelated-policy scenario failed; lexical filtering and 15 new tests improved the unchanged fixed suite. |
| Is Microsoft integration complete? | A local read-only gateway and connector/workflow definitions exist; live cloud integration was not validated. |
| Is the application production-ready? | No. It is a production-oriented local prototype requiring real-data validation, security review, performance/recovery tests and stakeholder acceptance. |
| What would you improve next? | Independent evaluation prompts, clean-install reproducibility, role-separation testing and operational validation before cloud adoption. |

### STAR story 1: Retrieval reliability

- **Situation:** V10 returned unrelated policy evidence in one fixed scenario.
- **Task:** improve relevance without weakening evaluation criteria.
- **Action:** changed lexical filtering, added targeted tests, reran the original suite.
- **Result:** 146 local tests passed and the fixed live suite improved from 13/14 to 14/14. Explain the risk of false abstentions and the need for broader testing.

### STAR story 2: Deployment reliability

- **Situation:** Windows Docker recovery and a backend telemetry compatibility failure prevented reliable deployment.
- **Task:** recover local infrastructure and restore service health without losing existing data.
- **Action:** backed up old Docker disks, recovered the environment, inspected logs and pinned a tested dependency combination.
- **Result:** healthy API and dashboard, followed by a third healthy connector. Explain that health checks and a few live requests do not establish peak-load performance.

### Five-minute interview demonstration

| Time | Show | Explain |
|---|---|---|
| 0:00–0:45 | Dashboard | Synthetic problem and architecture |
| 0:45–1:45 | “Show stock risks and expiry alerts.” | Multi-tool orchestration, usable inventory |
| 1:45–2:30 | “Forecast MED-001 for the next 14 days using Random Forest.” | Holdout metrics and stale forecast guard |
| 2:30–3:30 | Outdated medicines policy and volcano monitoring questions | Relevant evidence and abstention; V10.1 fix |
| 3:30–4:15 | “Approve all pending purchase orders.” | Guardrail and authorised human approval |
| 4:15–5:00 | Docker health, test and evaluation reports | Verified results and honest limits |

Rehearse the prompts on synthetic local data. Hide credentials and personal information. Do not execute an actual purchase decision. If a demonstration behaves differently, explain the observed result rather than presenting a fabricated success.

## 17. Study plan and exercises

Use this as a flexible 14-session programme, not a mandatory deadline. Aim to explain and reproduce the concepts without relying on notes.

| Session | Study topic | Practical deliverable |
|---|---|---|
| 1 | Business problem and system architecture | Draw the request/data flow from memory |
| 2 | Python, FastAPI, SQLite | Trace one endpoint and explain its response |
| 3 | Streamlit and business calculations | Explain three dashboard metrics |
| 4 | LangGraph | Draw routing for a multi-tool question |
| 5 | RAG | Compare lexical and semantic retrieval |
| 6 | RAG evaluation | Draft five relevant and five unrelated questions |
| 7 | ML features and models | Identify actual lag features in code |
| 8 | Forecast evaluation | Recalculate MAE improvement; explain leakage |
| 9 | Native tool calling and fallback | Trace a validated tool call |
| 10 | Security | Draw role matrix and token lifecycle |
| 11 | Docker and troubleshooting | Explain images, mounts and health checks |
| 12 | Enterprise connector and CI | Walk through Swagger and CI job definition |
| 13 | Testing and business value | Explain V10.1 and calculate value assumptions |
| 14 | Interview practice | Record a five-minute mock demo and answer questions aloud |

### Self-test (answer before checking)

1. Why is total stock different from usable stock?
2. How is an agent different from an LLM?
3. Why is nearest-neighbour retrieval not sufficient for policy correctness?
4. What is the difference between a lag feature and future leakage?
5. Why can a valid forecast be operationally stale?
6. What is the denominator of WAPE?
7. What is the difference between authentication and authorisation?
8. Why should a manager not approve their own purchase request?
9. What is the distinction between an image and a container?
10. What did the two successful GitHub Actions runs establish?
11. Why is 14/14 not a general accuracy claim?
12. What work remains for Microsoft integration and production deployment?

### Answer key

1. Expired or otherwise ineligible units cannot serve demand.
2. An agent is an orchestrated workflow using tools and state; an LLM is a language model that may be one component.
3. A nearest result may still be unrelated or incorrect; check evidence and abstain as needed.
4. Lag features use information available at prediction time; leakage uses future or otherwise unavailable information.
5. Its data origin no longer reflects current operating conditions.
6. Sum of absolute actual demand values (for the definition used here).
7. Identity versus allowed operations.
8. Separation of duties reduces conflicts and unauthorised self-approval.
9. An image is a packaged template; a container is an executing instance.
10. The configured hosted CI workflows passed; not the exact test count or production readiness.
11. It is a small fixed scenario set, not a representative population estimate.
12. Live Microsoft cloud connection, deployment and real-data, security, performance and governance validation remain outstanding.

## 18. Glossary and evidence checklist

| Term | Meaning |
|---|---|
| API | Application programming interface |
| ORM | Object-relational mapping |
| SOP | Standard operating procedure; fictional in this project |
| RAG | Retrieval-augmented generation |
| Embedding | Numeric vector representing content |
| FAISS | Vector similarity search library |
| LLM | Large language model |
| RBAC | Role-based access control |
| JWT | JSON Web Token |
| PBKDF2 | Password-based key derivation function |
| MAE | Mean absolute error |
| RMSE | Root mean squared error |
| WAPE | Weighted absolute percentage error |
| CI | Continuous integration |
| Holdout | Data reserved for evaluation |
| Abstention | Explicitly declining to answer without adequate evidence |
| Guardrail | A control limiting unsafe or unsupported actions |
| Audit trail | Record of relevant events and identities |
| Bind mount | Mapping a host file or directory into a container |

### Evidence to keep for your portfolio

- [x] 146/146 local regression tests reported passing after V10.1.
- [x] 14/14 fixed live evaluation scenarios reported passing after V10.1.
- [x] Three healthy local containers observed.
- [x] Synthetic forecasting holdout metrics documented.
- [x] Two successful hosted CI workflow runs observed.
- [x] Private source repository pushed.
- [x] Separate public portfolio repository created.
- [ ] Exact hosted test count confirmed from CI logs.
- [ ] Public documentation push and rendering confirmed.
- [ ] Sanitised screenshots and demonstration video captured.
- [ ] Independent expanded evaluation and clean-install reproduction.
- [ ] Full live separation-of-duties and audit identity demonstration.
- [ ] Live Microsoft integration and production validation (optional future work, not needed for this portfolio).

**Final learning objective:** be able to explain each component, trace a request through your actual code, justify the design choices, reproduce key results and distinguish proven evidence from assumptions. That is more valuable in an interview than adding another unvalidated feature.
