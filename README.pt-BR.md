# Azure & Multicloud AI FinOps, TCO/ROI & Architecture Studio

[🇺🇸 English](README.md) · [🇧🇷 Português](README.pt-BR.md)

[![Python 3.11+](https://img.shields.io/badge/Python-3.11+-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.115+-009688?logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![CI](https://github.com/GabrielPVCau/azure-multicloud-ai-finops-studio/actions/workflows/ci.yml/badge.svg)](https://github.com/GabrielPVCau/azure-multicloud-ai-finops-studio/actions/workflows/ci.yml)
[![Multicloud](https://img.shields.io/badge/Multicloud-Azure%20%7C%20AWS%20%7C%20GCP-0284c7)](#comparativo-multicloud--build-vs-managed)
[![License: MIT](https://img.shields.io/badge/License-MIT-slate)](./LICENSE)

> **Engenharia de IA & FinOps Multicloud (Azure, AWS & GCP):** compara **Azure AI Foundry / Azure OpenAI, AWS Bedrock e GCP Vertex AI** + **Build vs. Managed LLMs**, calcula **TCO (12 meses), Economia Líquida, Payback e ROI**, e gera automaticamente **Diagrama de Arquitetura (Mermaid)** e **Especificação Executiva** (Escopo, Riscos e Premissas).

---

## Problema de Negócio Resolvido

Em ciclos de pré-vendas B2B de **Cloud e IA Generativa**, CFOs e diretores travam propostas técnicas por 3 motivos recorrentes:
1. **Falta de clareza de FinOps/TCO:** quanto custará manter tokens + infraestrutura no mês 1 e no mês 12?
2. **Dúvida entre Build vs. Managed:** vale subir GPU dedicada (self-hosted) ou usar serviço gerenciado (`AWS Bedrock`, `Azure AI Foundry`, `Vertex AI`)?
3. **Desalinhamento de Escopo e Riscos:** propostas sem premissas explícitas geram atrito no *Handover para Delivery*.

Este estúdio padroniza a conversa técnica e financeira em segundos durante reuniões de **Technical Discovery** e defesa de **Business Case**.

---

## Fluxo de Decisão Arquitetural

```mermaid
flowchart LR
    D["Technical Discovery<br/>(Volume, Custo/Hora, Caso de Uso)"] --> FIN["Motor FinOps & TCO<br/>Infra Cloud + Tokens / GPU"]
    FIN --> MC["Comparativo Multicloud<br/>AWS vs. Azure vs. GCP"]
    FIN --> ROI["Business Case<br/>Economia Líquida · Payback · ROI 12m"]
    MC --> ARCH["Gerador de Arquitetura<br/>Mermaid + Guardrails LGPD"]
    ROI --> PROP["Proposta Executiva<br/>Escopo · Riscos · Premissas"]
```

---

## Comparativo Multicloud & Build vs. Managed

| Provedor | Compute | Serviço de IA | Banco de Dados |
| :--- | :--- | :--- | :--- |
| **AWS** | ECS Fargate / Lambda | AWS Bedrock | Amazon RDS PostgreSQL + pgvector |
| **Azure** | Azure Container Apps | Azure AI Foundry / OpenAI | Azure Database for PostgreSQL |
| **GCP** | Cloud Run | Vertex AI (Gemini) | Cloud SQL PostgreSQL |

> **Decisão Arquitetural Documentada:** veja [docs/ADR-001-finops-tco-model.md](./docs/ADR-001-finops-tco-model.md) para as premissas de modelagem FinOps e o ponto de equilíbrio entre modelos gerenciados vs. GPU self-hosted (~150k requisições/mês).

---

## Endpoints da API & Simulador

- `GET /` — Interface web interativa do simulador
- `GET /api/health` — Status do serviço e provedores/modelos disponíveis
- `GET /api/catalog` — Catálogo de provedores (`aws`, `azure`, `gcp`), LLMs (`gemini-flash`, `gpt-4o-mini`, `claude-sonnet`, `llama-self-hosted`) e casos de uso (`rag_support`, `doc_triage`, `sales_rfp`)
- `POST /api/simulate` — Executa o cálculo determinístico de FinOps/TCO/ROI, comparativo entre as 3 clouds, diagrama Mermaid e proposta executiva

---

## Quickstart (30 segundos)

### Localmente (Python 3.11+)
```bash
git clone https://github.com/GabrielPVCau/azure-multicloud-ai-finops-studio.git
cd azure-multicloud-ai-finops-studio
pip install -r requirements.txt
uvicorn app.main:app --reload --port 8001
```
Acesse o simulador em `http://localhost:8001` (ou Swagger em `http://localhost:8001/docs`).

### Via Docker Compose
```bash
docker compose up --build
```

### Testes Automatizados (`pytest`)
```bash
pytest -v
```

---

## Contribuição & Segurança

- Contribuições são bem-vindas! Veja [CONTRIBUTING.md](./CONTRIBUTING.md) para setup local, execução de testes e padrões de PR.
- Para reportar vulnerabilidades de forma responsável, consulte [SECURITY.md](./SECURITY.md).

---

## Autor

**Gabriel Cau** — Engenheiro de Software & IA Generativa (Python, RAG, Agentes de IA, MCP, Azure OpenAI, Copilot Studio & Power Platform)  
[LinkedIn](https://www.linkedin.com/in/gabrielcau/) · [GitHub](https://github.com/GabrielPVCau)
