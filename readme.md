# Azure Multi-Modal Compliance Orchestration Engine

**Brand Guardian AI** — an end-to-end pipeline that automatically audits YouTube video content for brand compliance violations using Azure Video Indexer, Azure AI Search (RAG), and Azure OpenAI.

---

## Architecture Diagram

![Azure Multi-modal Compliance Ingestion Engine using LangGraph](assets/Project2_Langgraph_Architecture.png)

---

## Overview

This system ingests a YouTube video, extracts its speech transcript and on-screen text (OCR), retrieves relevant compliance rules from a knowledge base, and uses an LLM to reason over the content and produce a structured compliance report.

```
YouTube URL
    │
    ▼
[Indexer Node]
    ├── Download video (yt-dlp)
    ├── Upload to Azure Video Indexer
    ├── Poll until processed
    └── Extract transcript + OCR
    │
    ▼
[Auditor Node]
    ├── Embed transcript + OCR text
    ├── Retrieve top-k compliance rules from Azure AI Search (RAG)
    ├── Call Azure OpenAI GPT with retrieved rules + content
    └── Parse structured violations JSON
    │
    ▼
Compliance Report: PASS / FAIL + violations list
```

---

## Architecture

| Layer | Technology |
|---|---|
| Workflow orchestration | LangGraph (`StateGraph`) |
| Video processing | Azure Video Indexer (speech-to-text + OCR) |
| Vector store / RAG | Azure AI Search + `text-embedding-3-small` |
| LLM reasoning | Azure OpenAI (GPT-4 class model) |
| REST API | FastAPI + Uvicorn |
| Observability | Azure Monitor + OpenTelemetry |
| Video download | yt-dlp |
| Knowledge base ingestion | LangChain `PyPDFLoader` + `RecursiveCharacterTextSplitter` |

---

## Project Structure

```
.
├── main.py                          # CLI entry point (runs a simulation audit)
├── requirements.txt                 # Python dependencies
├── pyproject.toml
├── backend/
│   ├── data/                        # Place compliance rule PDFs here
│   ├── scripts/
│   │   └── index_documents.py       # One-time script: indexes PDFs into Azure AI Search
│   └── src/
│       ├── api/
│       │   ├── server.py            # FastAPI app (POST /audit, GET /health)
│       │   └── telemetry.py         # Azure Monitor / OpenTelemetry setup
│       ├── graph/
│       │   ├── state.py             # LangGraph state schema (VideoAuditState)
│       │   ├── nodes.py             # Graph nodes: index_video_node, audit_content_node
│       │   └── workflow.py          # Compiles the StateGraph DAG
│       └── services/
│           └── video_indexer.py     # Azure Video Indexer API client
└── azure_functions/
    └── function_app.py              # Azure Functions trigger (event-driven entry point)
```

---

## Graph State

The entire pipeline shares a single typed state object (`VideoAuditState`):

| Field | Type | Description |
|---|---|---|
| `video_url` | `str` | Input YouTube URL |
| `video_id` | `str` | Short session-scoped identifier |
| `transcript` | `str` | Full speech-to-text output |
| `ocr_text` | `List[str]` | On-screen text recognized by OCR |
| `video_metadata` | `dict` | Duration, platform, etc. |
| `compliance_results` | `List[ComplianceIssue]` | Violations found (append-only) |
| `final_status` | `str` | `PASS` or `FAIL` |
| `final_report` | `str` | AI-generated natural language summary |
| `errors` | `List[str]` | System-level errors (append-only) |

Each `ComplianceIssue` contains: `category`, `severity` (`CRITICAL` / `WARNING`), `description`, and optional `timestamp`.

---

## Setup

### 1. Prerequisites

- Python 3.11+
- [uv](https://docs.astral.sh/uv/) (recommended) or pip
- Azure subscription with:
  - Azure Video Indexer account
  - Azure OpenAI deployment (GPT-4 class + `text-embedding-3-small`)
  - Azure AI Search index
  - Azure Monitor (optional, for telemetry)

### 2. Install dependencies

```bash
uv sync
# or
pip install -r requirements.txt
```

### 3. Configure environment variables

Create a `.env` file in the project root:

```env
# Azure Video Indexer
AZURE_VI_ACCOUNT_ID=
AZURE_VI_LOCATION=trial          # e.g. "trial" or your region
AZURE_VI_NAME=
AZURE_SUBSCRIPTION_ID=
AZURE_RESOURCE_GROUP=

# Azure OpenAI
AZURE_OPENAI_ENDPOINT=
AZURE_OPENAI_API_KEY=
AZURE_OPENAI_API_VERSION=2024-02-01
AZURE_OPENAI_CHAT_DEPLOYMENT=    # e.g. "gpt-4o"
AZURE_OPENAI_EMBEDDING_DEPLOYMENT=text-embedding-3-small

# Azure AI Search
AZURE_SEARCH_ENDPOINT=
AZURE_SEARCH_API_KEY=
AZURE_SEARCH_INDEX_NAME=

# Azure Monitor (optional)
APPLICATIONINSIGHTS_CONNECTION_STRING=
```

### 4. Index compliance documents

Place your compliance rule PDFs in `backend/data/`, then run:

```bash
python -m backend.scripts.index_documents
```

This chunks the PDFs and uploads vector embeddings to Azure AI Search. Only needs to run once (or when rules change).

---

## Running

### CLI (simulation)

```bash
python main.py
```

Runs a hardcoded YouTube URL through the full pipeline and prints the compliance report to stdout.

### REST API

```bash
uv run uvicorn backend.src.api.server:app --reload
```

- Swagger UI: `http://localhost:8000/docs`
- Health check: `GET http://localhost:8000/health`
- Audit endpoint: `POST http://localhost:8000/audit`

**Request:**
```json
{
  "video_url": "https://www.youtube.com/watch?v=<id>"
}
```

**Response:**
```json
{
  "session_id": "ce6c43bb-c71a-4f16-a377-8b493502fee2",
  "video_id": "vid_ce6c43bb",
  "status": "FAIL",
  "final_report": "Video contains 2 critical violations...",
  "compliance_results": [
    {
      "category": "Misleading Claims",
      "severity": "CRITICAL",
      "description": "Absolute guarantee detected at 00:32"
    }
  ]
}
```

---

## How RAG Works Here

1. Compliance rule PDFs (e.g. FTC guidelines, brand standards) are chunked into 1000-character segments with 200-character overlap.
2. Each chunk is embedded with `text-embedding-3-small` and stored in Azure AI Search.
3. At audit time, the transcript + OCR text is embedded and the top-3 most relevant rule chunks are retrieved.
4. The retrieved rules are injected into the LLM system prompt alongside the video content for reasoning.

This means the LLM always reasons against the actual regulatory text — not just general knowledge.

---

## Key Dependencies

| Package | Purpose |
|---|---|
| `langgraph` | DAG-based workflow orchestration |
| `langchain-openai` | Azure OpenAI LLM + embeddings |
| `langchain-community` | Azure AI Search vector store, PDF loader |
| `azure-identity` | Managed Identity / DefaultAzureCredential |
| `yt-dlp` | YouTube video download |
| `fastapi` + `uvicorn` | REST API server |
| `azure-monitor-opentelemetry` | Distributed tracing + metrics |
| `python-dotenv` | Environment variable management |
