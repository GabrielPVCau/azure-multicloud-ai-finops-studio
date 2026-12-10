# Azure & Multicloud AI FinOps, TCO/ROI & Architecture Studio

[🇺🇸 English](README.md) · [🇧🇷 Português](README.pt-BR.md)

[![Python 3.11+](https://img.shields.io/badge/Python-3.11+-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.115+-009688?logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![CI](https://github.com/GabrielPVCau/azure-multicloud-ai-finops-studio/actions/workflows/ci.yml/badge.svg)](https://github.com/GabrielPVCau/azure-multicloud-ai-finops-studio/actions/workflows/ci.yml)
[![Multicloud](https://img.shields.io/badge/Multicloud-Azure%20%7C%20AWS%20%7C%20GCP-0284c7)](#multicloud--build-vs-managed-comparison)
[![License: MIT](https://img.shields.io/badge/License-MIT-slate)](./LICENSE)

> **Multicloud AI Engineering & FinOps (Azure, AWS & GCP):** compares **Azure AI Foundry / Azure OpenAI, AWS Bedrock, and GCP Vertex AI** + **Build vs. Managed LLMs**, calculates **12-month TCO, Net Savings, Payback, and ROI**, and automatically generates a **Mermaid Architecture Diagram** and **Executive Specification** (Scope, Risks, and Assumptions).

---

## Business Problem Solved

In B2B pre-sales cycles for **Cloud and Generative AI**, CFOs and engineering leaders frequently stall technical proposals for three recurring reasons:
1. **Lack of FinOps/TCO Clarity:** how much will tokens and cloud infrastructure cost in Month 1 and by Month 12?
2. **Build vs. Managed Uncertainty:** does it make sense to provision a dedicated GPU (self-hosted) or adopt a managed service (`AWS Bedrock`, `Azure AI Foundry`, `Vertex AI`)?
3. **Scope and Risk Misalignment:** proposals lacking explicit assumptions create friction during the *Delivery Handover*.

This studio standardizes both the technical and financial conversation in seconds during **Technical Discovery** sessions and **Business Case** reviews.

---

## Architectural Decision Flow

```mermaid
flowchart LR
    D["Technical Discovery<br/>(Volume, Hourly Cost, Use Case)"] --> FIN["FinOps & TCO Engine<br/>Cloud Infra + Tokens / GPU"]
    FIN --> MC["Multicloud Comparison<br/>AWS vs. Azure vs. GCP"]
    FIN --> ROI["Business Case<br/>Net Savings · Payback · 12m ROI"]
    MC --> ARCH["Architecture Generator<br/>Mermaid + LGPD Guardrails"]
    ROI --> PROP["Executive Proposal<br/>Scope · Risks · Assumptions"]
```

---

## Multicloud & Build vs. Managed Comparison

| Provider | Compute | AI Service | Database |
| :--- | :--- | :--- | :--- |
| **AWS** | ECS Fargate / Lambda | AWS Bedrock | Amazon RDS PostgreSQL + pgvector |
| **Azure** | Azure Container Apps | Azure AI Foundry / OpenAI | Azure Database for PostgreSQL |
| **GCP** | Cloud Run | Vertex AI (Gemini) | Cloud SQL PostgreSQL |

> **Documented Architectural Decision:** see [docs/ADR-001-finops-tco-model.md](./docs/ADR-001-finops-tco-model.md) for the FinOps modeling assumptions and the break-even threshold (~150k requests/month) between managed models and self-hosted GPUs.

---

## API & Simulator Endpoints

- `GET /` — Interactive web simulator UI
- `GET /api/health` — Health check and available cloud providers and models
- `GET /api/catalog` — Reference catalog of clouds (`aws`, `azure`, `gcp`), LLMs (`gemini-flash`, `gpt-4o-mini`, `claude-sonnet`, `llama-self-hosted`), and use cases (`rag_support`, `doc_triage`, `sales_rfp`)
- `POST /api/simulate` — Runs the deterministic FinOps/TCO/ROI engine, side-by-side 3-cloud comparison, Mermaid diagram generation, and executive proposal output

---

## Quickstart (30 seconds)

### Locally (Python 3.11+)
```bash
git clone https://github.com/GabrielPVCau/azure-multicloud-ai-finops-studio.git
cd azure-multicloud-ai-finops-studio
pip install -r requirements.txt
uvicorn app.main:app --reload --port 8001
```
Open the simulator at `http://localhost:8001` (or interactive Swagger docs at `http://localhost:8001/docs`).

### Via Docker Compose
```bash
docker compose up --build
```

### Automated Tests (`pytest`)
```bash
pytest -v
```

---

## Contributing & Security

- Contributions are welcome! See [CONTRIBUTING.md](./CONTRIBUTING.md) for local setup, test instructions, and PR conventions.
- To report a security issue responsibly, see [SECURITY.md](./SECURITY.md).

---

## Author

**Gabriel Cau** — Software & Generative AI Engineer (Python, RAG, AI Agents, MCP, Azure OpenAI, Copilot Studio & Power Platform)  
[LinkedIn](https://www.linkedin.com/in/gabrielcau/) · [GitHub](https://github.com/GabrielPVCau)
