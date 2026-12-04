
# PharmaFlow AI

## Pharmaceutical Supply Chain Intelligence

A production-oriented local AI prototype for pharmaceutical supply-chain decision support, developed using synthetic data.

Independent portfolio project. Not affiliated with Uniphar or validated for real pharmaceutical operations.

## Business Problem

Pharmaceutical inventory teams must identify shortages, expired medicines and procurement risks while maintaining human accountability.

PharmaFlow AI combines structured AI agents, predictive machine learning and policy evidence retrieval to support operational decision-making.

## Key Features

- Pharmaceutical inventory and expiry intelligence
- LangGraph agent orchestration
- Random Forest and XGBoost demand forecasting
- Retrieval-augmented generation (RAG)
- Human-in-the-loop procurement
- Role-based access control and audit trails
- Secure read-only enterprise API
- Docker containerisation
- GitHub Actions continuous integration

## System Architecture

```mermaid
flowchart TD
    B[Browser] --> D[Streamlit Dashboard]
    D --> A[FastAPI Backend]
    A --> G[LangGraph Orchestration]
    G --> I[Inventory and Expiry Tools]
    G --> M[Machine Learning Forecasting]
    G --> R[Policy Retrieval]
    I --> S[(SQLite Database)]
    A --> S
    C[Secure Enterprise Connector] --> S
    P[Future Microsoft Power Platform] -.-> C
```

## Verified Results

| Metric | Result |
|---|---:|
| Local regression tests | 146/146 passed |
| Fixed live AI evaluation | 14/14 passed |
| Healthy Docker containers | 3 |
| Successful GitHub Actions workflows | 2/2 |
| Synthetic demand records | 18,250 |
| Random Forest holdout MAE improvement | 32.65% vs baseline |

Verified on 4 December 2026.

## Machine Learning Performance

35-day chronological recursive fixed-origin synthetic holdout evaluation.

| Model | MAE | RMSE | WAPE (%) |
|---|---:|---:|---:|
| Baseline | 7.1457 | 9.5682 | 20.1681 |
| Random Forest | 4.8123 | 6.3668 | 13.5822 |
| XGBoost | 4.8766 | 6.4774 | 13.7636 |

## Evaluation-Driven Improvement

Policy retrieval improvements increased the fixed live evaluation results from 13/14 to 14/14 successful scenarios without changing the original acceptance criteria.

This represents targeted reliability improvement, not general AI accuracy.

## Illustrative Business Value

Assumed operational scenario:

- 15 minutes per manual review
- 5 minutes per AI-assisted review, including human review
- 10 tasks per week
- 48 working weeks per year
- EUR 25 hourly staff cost

Potential annual time savings: 80 hours.

Illustrative gross time value: EUR 2,000 annually.

These are hypothetical estimates, not measured savings or financial ROI.

## Responsible AI and Security

- Read-only AI assistant
- Human-authorised procurement decisions
- Expired stock excluded from usable inventory
- Stale forecast safeguards
- Role-based access control
- Session revocation and audit trails
- API-key-protected enterprise connector
- Conservative policy evidence filtering

## Technology Stack

Python, FastAPI, Streamlit, LangGraph, Scikit-learn, XGBoost, SQLite, FAISS, Sentence Transformers, Docker, Pytest and GitHub Actions.

## Documentation

- [Technical case study](CASE_STUDY.md)
- [Demonstration guide](DEMO.md)

## Source Code Availability

The complete application source code is maintained in a separate private repository.

This public portfolio showcases the architecture, engineering decisions and verified evaluation results. A working demonstration can be provided during an interview.

## Scope and Limitations

This is a local prototype using synthetic data and fictional policies. Native LLM and semantic retrieval are implemented but were not validated in the final Docker configuration.

Live Microsoft Power Platform integration, cloud deployment, clean-install reproducibility and production validation remain unverified.

No real pharmaceutical orders or operational savings were measured.
