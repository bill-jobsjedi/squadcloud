# immigration_law_agentic
Repositório central para os agentes de IA da Squad Cloud AI. Automatizando a infraestrutura, otimizando a nuvem e impulsionando a inteligência.
Ecossistema de agentes de IA especializados em Direito Imigratório dos EUA. o agente princial agirá com habilidades virtuais de um ex-Juiz Federal de Imigração para automação jurídica, o segundo agente é um paralegal, o terceiro é um consultor assistente para atendimento ao pesquisador que busca conhecimento.

# Immigration Legal Agent — README do Projeto

> **Agente agentic de pesquisa jurídica imigratória para escritórios de advocacia**  
> Versão 1.0 | Abril 2026 | Uso interno exclusivo — Confidencial

---

## Índice

- [O que é este projeto](#o-que-é-este-projeto)
- [Estrutura de repositório](#estrutura-de-repositório)
- [Pré-requisitos](#pré-requisitos)
- [Instalação rápida (MVP)](#instalação-rápida-mvp)
- [Variáveis de ambiente](#variáveis-de-ambiente)
- [Como executar](#como-executar)
  - [1. Ingestão de dados](#1-ingestão-de-dados)
  - [2. API local](#2-api-local)
  - [3. Agente via CLI](#3-agente-via-cli)
  - [4. Webhook GHL](#4-webhook-ghl)
- [Arquitetura](#arquitetura)
- [Fontes de dados](#fontes-de-dados)
- [Stack técnica](#stack-técnica)
- [Plano de implementação (fases)](#plano-de-implementação-fases)
- [Custos estimados](#custos-estimados)
- [Guardrails e compliance](#guardrails-e-compliance)
- [Atualizações automáticas](#atualizações-automáticas)
- [Deploy em produção](#deploy-em-produção)
- [FAQ](#faq)
- [Contato e suporte](#contato-e-suporte)

---

## O que é este projeto

Sistema RAG (Retrieval-Augmented Generation) + Agente agentic especializado em direito imigratório americano. Combina:

- **Base de conhecimento jurídica** indexada com decisões reais da BIA (Board of Immigration Appeals), INA, CFR e USCIS Policy Manual
- **Agente LangGraph** com raciocínio multi-step, identificação de conflitos entre circuitos e geração de memorandos com citações verificáveis
- **Integração GHL** (Go High Level) para triagem automática de leads e disparo de alertas de alta prioridade
- **Monitor de mudanças** que acompanha o Federal Register e novas decisões BIA semanalmente

### O que o agente faz

| Capacidade | Descrição |
|---|---|
| Pesquisa de precedentes | Encontra decisões BIA relevantes em < 2 segundos via hybrid search |
| Análise de conflito entre circuitos | Identifica quando o 9º Circuito decide diferente do 5º |
| Memorando jurídico | Gera esboços com citações no formato `[X I&N Dec. XXX (BIA YYYY)]` |
| Triagem de leads GHL | Qualifica automaticamente e sugere caminho de regularização |
| Alertas de mudança de lei | Notifica quando nova decisão BIA ou regulação federal é publicada |

### O que o agente NÃO faz

- **Não dá conselho jurídico final** — todo output termina com escalada para advogado
- **Não acessa decisões individuais de juízes** — apenas precedentes públicos (ver [Fontes de dados](#fontes-de-dados))
- **Não substitui o advogado** — é um pesquisador de elite, não um substituto

---

## Estrutura de repositório

```
immigration-legal-agent/
│
├── README.md                          # Este arquivo
│
├── ingestion/                         # Pipeline de ingestão de dados
│   ├── scrapers/
│   │   ├── bia_scraper.py             # Scraper de PDFs da BIA (justice.gov)
│   │   ├── aao_scraper.py             # Scraper AAO decisions (USCIS)
│   │   ├── courtlistener_scraper.py   # API CourtListener (Circuit Courts)
│   │   ├── federal_register.py        # Monitor Federal Register
│   │   └── uscis_policy_manual.py     # USCIS Policy Manual (HTML)
│   │
│   ├── parsers/
│   │   ├── pdf_parser.py              # Extração de texto + OCR (PyMuPDF + LlamaParse)
│   │   ├── legal_chunker.py           # Chunking jurídico por seção (Facts/Analysis/Holding)
│   │   └── metadata_extractor.py     # Extração de I&N Dec., circuito, outcome, ano
│   │
│   └── pipeline.py                    # Orquestrador: scrape → parse → chunk → embed → index
│
├── vector_store/                      # Configuração do Qdrant
│   ├── collections.py                 # Definição das coleções (bia_precedent, aao, ina_cfr, etc.)
│   ├── embeddings.py                  # Modelo de embedding (OpenAI text-embedding-3-large)
│   └── hybrid_search.py              # Dense + BM25 com Reciprocal Rank Fusion
│
├── agent/                             # Agente LangGraph
│   ├── tools/
│   │   ├── search_precedent.py        # Tool: busca precedentes BIA
│   │   ├── find_statute.py            # Tool: busca INA/CFR
│   │   ├── check_circuit_split.py     # Tool: identifica conflito entre circuitos
│   │   └── generate_memo.py           # Tool: gera memorando jurídico
│   │
│   ├── graph.py                       # Definição do StateGraph LangGraph
│   ├── prompts.py                     # System prompts e templates jurídicos
│   ├── guardrails.py                  # Guardrails obrigatórios (never give final advice)
│   └── agent.py                       # Entry point do agente
│
├── api/                               # FastAPI backend
│   ├── main.py                        # App FastAPI + rotas
│   ├── routes/
│   │   ├── search.py                  # POST /search — busca jurídica
│   │   ├── analyze.py                 # POST /analyze — análise completa
│   │   ├── memo.py                    # POST /memo — gera memorando
│   │   └── ghl_webhook.py            # POST /ghl/qualify-lead — integração GHL
│   │
│   └── models.py                      # Pydantic models (request/response)
│
├── ghl/                               # Integração Go High Level
│   ├── webhook_handler.py             # Recebe e processa webhooks do GHL
│   ├── contact_updater.py             # Atualiza contato com tags e análise
│   ├── alert_sender.py               # SMS + Slack para alta prioridade
│   └── workflow_tags.py              # Definição das tags de segmentação
│
├── monitoring/                        # Atualizações e alertas
│   ├── bia_monitor.py                 # Verifica novas decisões BIA semanalmente
│   ├── federal_register_monitor.py   # Monitor Federal Register diário
│   └── cron_jobs.py                   # GitHub Actions / cron scheduler
│
├── tests/
│   ├── test_search.py                 # Testes de retrieval quality
│   ├── test_agent.py                  # Testes do agente end-to-end
│   ├── test_ghl.py                    # Testes da integração GHL
│   └── eval_dataset.json             # Dataset de avaliação (50 queries jurídicas reais)
│
├── scripts/
│   ├── seed_database.sh               # Script para rodar ingestão completa do zero
│   ├── update_bia.sh                  # Atualização semanal de novas decisões BIA
│   └── healthcheck.sh                # Verifica saúde de todos os serviços
│
├── docker/
│   ├── Dockerfile                     # Container da API FastAPI
│   ├── docker-compose.yml            # Dev: API + Qdrant local
│   └── docker-compose.prod.yml       # Prod: API + variáveis de produção
│
├── .env.example                       # Template de variáveis de ambiente
├── requirements.txt                   # Dependências Python
├── pyproject.toml                     # Configuração do projeto
└── .github/
    └── workflows/
        ├── ci.yml                     # CI: testes automáticos em cada PR
        └── update_corpus.yml         # Cron: atualização semanal do corpus
```

---

## Pré-requisitos

- Python 3.11+
- Docker + Docker Compose
- Conta [Qdrant Cloud](https://cloud.qdrant.io) (free tier disponível)
- Chave API [OpenAI](https://platform.openai.com) (para embeddings)
- Chave API [Anthropic](https://console.anthropic.com) (para o agente)
- Conta [GHL (Go High Level)](https://www.gohighlevel.com) com API key (opcional — só para integração de leads)
- Conta [LangSmith](https://smith.langchain.com) (opcional — para observabilidade)

---

## Instalação rápida (MVP)

```bash
# 1. Clone o repositório
git clone https://github.com/seu-escritorio/immigration-legal-agent.git
cd immigration-legal-agent

# 2. Crie e ative o ambiente virtual
python -m venv .venv
source .venv/bin/activate  # Linux/Mac
# .venv\Scripts\activate   # Windows

# 3. Instale as dependências
pip install -r requirements.txt

# 4. Configure as variáveis de ambiente
cp .env.example .env
# Edite o .env com suas chaves (ver seção abaixo)

# 5. Suba o Qdrant localmente para testes
docker-compose -f docker/docker-compose.yml up -d qdrant

# 6. Execute a ingestão inicial (BIA precedentes + INA + CFR)
# Tempo estimado: 30–60 minutos | Custo: ~USD 20 (embedding + parse)
bash scripts/seed_database.sh

# 7. Suba a API
uvicorn api.main:app --reload --port 8000
```

A API estará disponível em `http://localhost:8000`. Documentação automática em `http://localhost:8000/docs`.

---

## Variáveis de ambiente

Copie `.env.example` para `.env` e preencha:

```bash
# ═══════════════════════════════════
# LLM e Embeddings
# ═══════════════════════════════════
OPENAI_API_KEY=sk-...              # Obrigatório: embeddings (text-embedding-3-large)
ANTHROPIC_API_KEY=sk-ant-...       # Obrigatório: agente (Claude Sonnet)

# ═══════════════════════════════════
# Vector Store
# ═══════════════════════════════════
QDRANT_URL=https://xxx.qdrant.io   # Obrigatório: URL do cluster Qdrant
QDRANT_API_KEY=...                 # Obrigatório: chave de acesso Qdrant

# ═══════════════════════════════════
# Observabilidade (opcional mas recomendado)
# ═══════════════════════════════════
LANGCHAIN_API_KEY=ls__...          # LangSmith: tracing do agente
LANGCHAIN_TRACING_V2=true
LANGCHAIN_PROJECT=immigration-agent

# ═══════════════════════════════════
# Integração GHL (opcional)
# ═══════════════════════════════════
GHL_API_KEY=...                    # Go High Level API key
GHL_LOCATION_ID=...                # ID da localização no GHL
GHL_WEBHOOK_SECRET=...             # Secret para validar webhooks

# ═══════════════════════════════════
# Notificações (opcional)
# ═══════════════════════════════════
SLACK_WEBHOOK_URL=https://hooks.slack.com/...   # Alertas de alta prioridade
TWILIO_ACCOUNT_SID=...             # SMS para equipe de vendas
TWILIO_AUTH_TOKEN=...
TWILIO_FROM_NUMBER=+1...

# ═══════════════════════════════════
# Fontes de dados pagas (opcional — Fase 3+)
# ═══════════════════════════════════
COURTLISTENER_TOKEN=...            # CourtListener API (gratuito mas com rate limit maior autenticado)
LLAMAPARSE_API_KEY=llx-...         # LlamaParse: melhor extração de PDFs complexos
COHERE_API_KEY=...                 # Cohere Rerank: re-ranking de resultados
```

---

## Como executar

### 1. Ingestão de dados

```bash
# Ingestão completa do zero (primeira vez)
bash scripts/seed_database.sh

# O script executa na seguinte ordem:
# [1/5] BIA Precedentes (volumes 1–28, ~4k PDFs) ................. ~20 min
# [2/5] INA + 8 CFR (govinfo.gov) ................................ ~5 min
# [3/5] USCIS Policy Manual (HTML scraper) ........................ ~10 min
# [4/5] AAO Decisions (USCIS) ..................................... ~15 min
# [5/5] Federal Register — últimos 90 dias ........................ ~5 min

# Ingestão apenas de novas decisões BIA (atualização semanal)
bash scripts/update_bia.sh

# Ingestão de uma fonte específica
python -m ingestion.pipeline --source bia --limit 100
python -m ingestion.pipeline --source courtlistener --topic "asylum" --years 2020-2025
```

### 2. API local

```bash
# Subir a API em modo desenvolvimento
uvicorn api.main:app --reload --port 8000

# Endpoints disponíveis:
# POST /search           → busca híbrida no corpus jurídico
# POST /analyze          → análise completa com o agente
# POST /memo             → gera memorando jurídico
# POST /ghl/qualify-lead → triagem automática de lead GHL
# GET  /health           → health check
# GET  /stats            → estatísticas do corpus indexado
```

**Exemplo de uso via curl:**

```bash
# Busca simples
curl -X POST http://localhost:8000/search \
  -H "Content-Type: application/json" \
  -d '{
    "query": "EB-2 NIW eligibility national interest waiver medical professional",
    "filters": {"source": "BIA", "year_min": 2018},
    "top_k": 5
  }'

# Análise completa (agente)
curl -X POST http://localhost:8000/analyze \
  -H "Content-Type: application/json" \
  -d '{
    "situation": "Brasileira, entrou com B-1/B-2, I-94 vence em 45 dias, mestrado em saúde pública",
    "language": "pt"
  }'
```

### 3. Agente via CLI

```bash
# Modo interativo (útil para testes)
python -m agent.agent --interactive

# Consulta única
python -m agent.agent --query "Quais são os requisitos para EB-2 NIW para pesquisadores de saúde pública?"

# Gerar memorando
python -m agent.agent --memo \
  --client "João Silva" \
  --situation "Entrada com B-2, I-94 vencido há 90 dias, PhD em Engenharia" \
  --output memo_joao_silva.pdf
```

### 4. Webhook GHL

Configure no painel do GHL um webhook apontando para:

```
POST https://seu-dominio.com/ghl/qualify-lead
```

Com o payload no formato:

```json
{
  "contact_id": "abc123",
  "name": "Maria Santos",
  "phone": "+1-555-0100",
  "customFields": {
    "i94_days_remaining": 25,
    "entry_type": "visa",
    "professional_degree": true,
    "us_citizen_relative": false,
    "situation_description": "Entrei com B-2 há 5 anos, trabalho informalmente..."
  }
}
```

O sistema responde com as tags calculadas e dispara o workflow de alta prioridade automaticamente se `i94_days_remaining < 30`.

---

## Arquitetura

```
┌─────────────────────────────────────────────────────────────┐
│                    FONTES DE DADOS                          │
│  BIA Precedentes │ INA/CFR │ USCIS Policy │ CourtListener   │
└────────────────────────────┬────────────────────────────────┘
                             │ scrape + parse + chunk
                             ▼
┌─────────────────────────────────────────────────────────────┐
│                  PIPELINE DE INGESTÃO                       │
│  PDF Parser → Legal Chunker → Metadata Extractor → Embedder │
└────────────────────────────┬────────────────────────────────┘
                             │ text-embedding-3-large
                             ▼
┌─────────────────────────────────────────────────────────────┐
│               QDRANT VECTOR STORE                           │
│  Collections: bia_precedent │ aao_decisions │ ina_cfr │ ...  │
│  Índices: HNSW dense + BM25 sparse (hybrid search)         │
└────────────────────────────┬────────────────────────────────┘
                             │ hybrid retrieval + rerank
                             ▼
┌─────────────────────────────────────────────────────────────┐
│              AGENTE LANGGRAPH (Claude Sonnet)               │
│  Tools: search_precedent │ find_statute │ check_circuit     │
│  Guardrails: nunca conselho final │ sempre citar fonte      │
└──────────────┬──────────────────────────────────┬──────────┘
               │                                  │
               ▼                                  ▼
┌──────────────────────────┐        ┌─────────────────────────┐
│      FastAPI REST        │        │    Integração GHL       │
│  /search │ /analyze      │        │  Webhook → Tags → Alert │
│  /memo   │ /health       │        │  Pipeline ALTA PRIORIDAD│
└──────────────────────────┘        └─────────────────────────┘
```

---

## Fontes de dados

| Fonte | Volume | Acesso | Prioridade | Vinculante |
|---|---|---|---|---|
| BIA Precedentes (volumes 1–28) | ~3.984 decisões | Gratuito (justice.gov) | P0 — MVP | Nacional |
| INA + 8 CFR | ~2.500 páginas | Gratuito (govinfo.gov) | P0 — MVP | Lei federal |
| USCIS Policy Manual | ~10 volumes | Gratuito (uscis.gov) | P0 — MVP | Política USCIS |
| AAO Decisions | Milhares | Gratuito (uscis.gov) | P0 — MVP | Orientativo |
| CourtListener (Circuit Courts) | +3.5M | API gratuita | P1 — Fase 2 | Por circuito |
| Federal Register (EOIR) | Diário | Gratuito (API) | P1 — Fase 2 | Regulatório |
| EOIR PAL Reading Room | Parcial | FOIA / gratuito | P1 — Fase 2 | Não-precedente |
| TRAC Immigration | Estatísticas | Parcialmente pago | P2 — Fase 3 | Analítico |
| Westlaw Edge Immigration | Cobertura total | USD 500–2k/mês | P3 — Opcional | Todas as cortes |

> **Limitação importante:** Das ~700k decisões/ano das cortes de imigração, apenas ~4k (precedentes BIA) são públicas e indexáveis gratuitamente. As decisões individuais de juízes são protegidas por privacidade e só acessíveis via Westlaw/Lexis (pago) ou FOIA seletivos.

---

## Stack técnica

### Ingestão e indexação

| Componente | Tecnologia | Licença | Custo |
|---|---|---|---|
| Framework RAG | LlamaIndex | MIT | Gratuito |
| Parser de PDFs | LlamaParse + PyMuPDF | Pago / LGPL | USD 0.003/pág |
| Scraping | BeautifulSoup4 + Scrapy | MIT | Gratuito |
| Embedding | OpenAI text-embedding-3-large | API | USD 0.13/M tokens |
| Embedding alternativo | BGE-large-en-v1.5 | MIT | Gratuito (self-hosted) |

### Vector Store e retrieval

| Componente | Tecnologia | Licença | Custo mensal |
|---|---|---|---|
| Vector DB | Qdrant Cloud | Apache 2.0 / Cloud | USD 0 (1GB) → USD 27–102 (prod) |
| Sparse index | BM25 via fastembed | MIT | Gratuito |
| Re-ranker | Cohere Rerank v3 | API | USD 2/1000 queries |

### Agente e orquestração

| Componente | Tecnologia | Licença | Custo mensal |
|---|---|---|---|
| Agente | LangGraph | MIT | Gratuito (framework) |
| LLM principal | Claude Sonnet 4.5 | Anthropic API | USD 3/M in + USD 15/M out |
| Observabilidade | LangSmith | SaaS | USD 0 (5k traces) → USD 39 (Plus) |
| API backend | FastAPI | MIT | Gratuito |
| Deploy staging | Railway.app | SaaS | USD 20/mês |
| Deploy produção | AWS ECS Fargate | AWS | ~USD 75/mês |

---

## Plano de implementação (fases)

### Fase 1 — Fundação (Semanas 1–3)
**Entregável:** MVP consultável via CLI com 4k decisões BIA indexadas

- [ ] Scraper EOIR VLL: BIA volumes 1–28
- [ ] Parser jurídico: extração de I&N Dec. number, volume, outcome
- [ ] Corpus INA + 8 CFR via GPO (govinfo.gov)
- [ ] USCIS Policy Manual (HTML scraper)
- [ ] Setup Qdrant Cloud (free tier)
- [ ] Pipeline LlamaIndex: PDF → chunks → embeddings
- [ ] CLI básica para consultas

**Equipe:** 1 desenvolvedor fullstack  
**Custo infra:** ~USD 42

---

### Fase 2 — Expansão (Semanas 4–7)
**Entregável:** API REST com hybrid search, citações automáticas e metadados ricos

- [ ] Integração CourtListener API (Circuit Courts)
- [ ] AAO decisions scraper
- [ ] Chunking jurídico inteligente por seção
- [ ] Metadados ricos: circuito, visto, outcome, ano
- [ ] Hybrid search: dense + BM25
- [ ] Re-ranker cross-encoder
- [ ] API FastAPI com endpoints `/search`, `/analyze`, `/cite`

**Equipe:** 1 dev fullstack + consultor jurídico (revisão de metadados)  
**Custo infra:** ~USD 150/mês

---

### Fase 3 — Agente (Semanas 8–12)
**Entregável:** Agente completo integrado ao GHL + gerador de memorandos

- [ ] Agente LangGraph com tools: `search_precedent`, `find_statute`, `check_circuit_split`
- [ ] Raciocínio sobre conflito entre circuitos
- [ ] Geração de memorandos jurídicos com citações verificáveis
- [ ] Integração GHL: webhook → triagem automática de leads
- [ ] Dashboard de atualização: monitor BIA + Federal Register
- [ ] Guardrails hardcoded: agente nunca dá conselho final

**Equipe:** 2 devs + advogado para validação de outputs  
**Custo infra:** ~USD 250/mês

---

### Fase 4 — Produção (Semanas 13–16)
**Entregável:** Sistema em produção com uptime 99.9% e atualizações automáticas

- [ ] Migração Qdrant Cloud para plano pago
- [ ] AWS ECS Fargate para FastAPI (auto-scaling)
- [ ] LangSmith para observabilidade e rastreamento
- [ ] Atualização automática semanal (cron job BIA + Federal Register)
- [ ] Fine-tuning de prompts com feedback dos advogados
- [ ] Documentação e treinamento da equipe

**Equipe:** DevOps + time jurídico para feedback contínuo  
**Custo infra:** ~USD 331/mês

---

## Custos estimados

### MVP (Meses 1–2)

| Item | Custo |
|---|---|
| Qdrant Cloud free tier (1 GB) | USD 0 |
| LlamaParse (4k docs × USD 0.003/pág) | USD 12 |
| Embeddings OpenAI (corpus inicial) | USD 8 |
| Railway.app (FastAPI staging) | USD 20 |
| LangSmith free tier | USD 0 |
| CourtListener API | USD 0 |
| Claude API (testes, ~100k tokens) | USD 2 |
| **Total infra** | **~USD 42** |
| Desenvolvimento (80–120h) | USD 4.000–9.600 |

### Produção pequena (Mês 3+, 10–20 advogados ativos)

| Item | Custo/mês |
|---|---|
| Qdrant Cloud produção (~10M vetores) | USD 102 |
| AWS ECS Fargate (2 vCPU, 4 GB) | USD 75 |
| Claude API (~5M tokens/mês) | USD 90 |
| LangSmith Plus | USD 39 |
| Cohere Rerank (~5k queries/mês) | USD 10 |
| CloudWatch + logs | USD 15 |
| **Total infra** | **~USD 331/mês** |

### Produção escalada (Mês 6+, com Westlaw)

| Item | Custo/mês |
|---|---|
| Qdrant Cloud (50M+ vetores) | USD 450 |
| AWS ECS Fargate (4 vCPU, 8 GB) | USD 180 |
| Claude API (~50M tokens/mês) | USD 900 |
| Westlaw Edge Immigration module | USD 800 |
| LangSmith Enterprise | USD 200 |
| Cohere Rerank + infra adicional | USD 220 |
| **Total infra** | **~USD 2.750/mês** |

---

## Guardrails e compliance

O sistema implementa guardrails obrigatórios que **não podem ser desativados**:

### Regra 1 — Sem conselho jurídico final
Toda resposta do agente termina com:
```
⚠ Esta análise é para fins de pesquisa jurídica interna.
  Toda ação deve ser precedida de avaliação por advogado habilitado.
  Não constitui aconselhamento jurídico.
```

### Regra 2 — Citações verificáveis
Toda afirmação sobre precedente deve incluir citação no formato:
```
[X I&N Dec. XXX (BIA YYYY)] ou [XXX F.3d XXX (Xth Cir. YYYY)]
```
Se não houver precedente para citar, o agente responde: *"Não encontrei precedente direto sobre este ponto. Análise do advogado é necessária."*

### Regra 3 — Escalada obrigatória
O agente identifica automaticamente situações que requerem escalada imediata para advogado sênior:
- Menção a abuso físico, sexual ou psicológico → protocolo VAWA/U/T
- Menção a menor em situação de vulnerabilidade → protocolo SIJ
- I-94 vencendo em < 30 dias → ALTA PRIORIDADE
- Qualquer menção a processo de deportação em andamento

### Regra 4 — Sigilo de dados
- Nenhum dado de cliente é enviado a terceiros além das APIs de LLM configuradas
- Nenhuma informação é armazenada nos logs além do necessário para debugging
- Dados sensíveis (nome, telefone, situação migratória) são mascarados nos traces do LangSmith

---

## Atualizações automáticas

O corpus é atualizado automaticamente via GitHub Actions:

```yaml
# .github/workflows/update_corpus.yml
# Executado toda segunda-feira às 06:00 UTC

schedule:
  - cron: '0 6 * * 1'

jobs:
  update:
    - Verifica novas decisões BIA publicadas desde a última execução
    - Scraping do Federal Register (última semana)
    - Indexação incremental no Qdrant (apenas documentos novos)
    - Notificação Slack com resumo do que foi adicionado
    - Alerta automático se houver nova decisão sobre temas críticos (NIW, VAWA, Asilo)
```

Para executar manualmente:
```bash
bash scripts/update_bia.sh
# ou via GitHub Actions: dispatch manual no repositório
```

---

## Deploy em produção

### Docker Compose (desenvolvimento)
```bash
docker-compose -f docker/docker-compose.yml up -d
# Sobe: API FastAPI + Qdrant local
```

### AWS ECS Fargate (produção recomendada)
```bash
# Build e push da imagem
docker build -f docker/Dockerfile -t immigration-agent:latest .
docker tag immigration-agent:latest <account>.dkr.ecr.<region>.amazonaws.com/immigration-agent:latest
docker push <account>.dkr.ecr.<region>.amazonaws.com/immigration-agent:latest

# Deploy via AWS CLI
aws ecs update-service \
  --cluster immigration-prod \
  --service immigration-agent \
  --force-new-deployment
```

### Railway.app (alternativa mais simples para MVP/staging)
```bash
# Instalar Railway CLI
npm install -g @railway/cli

# Deploy
railway login
railway init
railway up
```

### Variáveis de ambiente em produção
Nunca commite `.env` no repositório. Use:
- **AWS:** Secrets Manager ou Parameter Store
- **Railway:** Painel de variáveis de ambiente
- **GitHub Actions:** Secrets do repositório

---

## FAQ

**P: O agente pode ser usado diretamente com clientes?**  
R: Não recomendado sem supervisão do advogado. O agente é uma ferramenta de pesquisa interna, não um produto voltado ao cliente final. Para interação com clientes via GHL, use como backend do script de qualificação — o atendente humano ou a IA de vendas (baseada na base de conhecimento do escritório) faz a triagem, e o agente jurídico é consultado internamente.

**P: Quantos documentos cabem no free tier do Qdrant?**  
R: O free tier suporta 1 GB de armazenamento. Os ~4k PDFs da BIA, após chunking e embedding (1536 dims), ocupam aproximadamente 600–800 MB — suficiente para o MVP completo.

**P: Posso usar um modelo open-source no lugar do Claude/GPT-4o?**  
R: Sim, com ressalvas. Llama 3.1 70B ou Mixtral 8x22B são opções viáveis para reduzir custo. O tradeoff é qualidade de raciocínio jurídico — testamos e o Claude Sonnet produz memorandos significativamente mais precisos e bem estruturados. Para produção com advogados validando outputs, recomendamos Claude ou GPT-4o.

**P: O agente funciona em espanhol?**  
R: Sim. Os prompts suportam `language: "pt"` ou `language: "es"`. A análise jurídica é feita em inglês (onde estão os precedentes) e a resposta é gerada no idioma solicitado.

**P: Como garantir que o agente não "alucine" citações jurídicas?**  
R: Duas salvaguardas: (1) o agente só pode citar documentos que foram efetivamente recuperados do Qdrant — não inventa citações do nada; (2) o formato de citação `[X I&N Dec. XXX]` inclui sempre o número de volume e página, que é verificável em `justice.gov/eoir`. Recomendamos que advogados verifiquem as 2–3 citações principais de qualquer memorando antes de usar.

**P: E se uma nova decisão BIA mudar o entendimento sobre um tema?**  
R: O monitor semanal (`update_bia.sh`) indexa novas decisões automaticamente. Quando uma nova decisão BIA contradiz uma anterior, o agente recupera ambas e sinaliza a mudança no output. Para temas críticos (VAWA, asilo), há alerta Slack imediato quando nova decisão é publicada.

---

## Contato e suporte

Para questões técnicas sobre este projeto:

- **Issues:** Abra uma issue no repositório GitHub do escritório
- **Urgências:** Canal `#immigration-agent-dev` no Slack interno
- **Questões jurídicas sobre outputs do agente:** Escale para o advogado sênior responsável pelo projeto

---

> **Aviso legal:** Este sistema é uma ferramenta de pesquisa jurídica interna. Nenhum output do agente constitui aconselhamento jurídico. Toda ação baseada nas análises geradas deve ser precedida de avaliação por advogado habilitado perante a OAB e/ou licenciado nos EUA (admitted to practice). Leis de imigração mudam frequentemente — verifique sempre a versão mais recente em `uscis.gov` e `justice.gov/eoir`.

---

*README gerado em Abril 2026 | Versão 1.0 | Confidencial — Uso interno exclusivo do escritório*
