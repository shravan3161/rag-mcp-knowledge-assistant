# RAG-MCP Knowledge Assistant

[![Python 3.11](https://img.shields.io/badge/Python-3.11-blue.svg)](https://www.python.org/downloads/release/python-3110/)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.142-009688.svg)](https://fastapi.tiangolo.com/)
[![FastMCP](https://img.shields.io/badge/MCP-FastMCP-purple.svg)](https://github.com/modelcontextprotocol/python-sdk)
[![ChromaDB](https://img.shields.io/badge/Vector%20DB-ChromaDB-orange.svg)](https://www.trychroma.com/)
[![Docker](https://img.shields.io/badge/Docker-Ready-2496ED.svg)](https://www.docker.com/)

A modular **Retrieval-Augmented Generation (RAG)** knowledge assistant built on the **Model Context Protocol (MCP)**. It indexes multi-domain product documentation into **ChromaDB**, exposes domain-scoped retrieval tools via a **FastMCP** server, and serves grounded answers through a **FastAPI** REST interface using local Hugging Face models.

---

## Key Features

- **MCP-Compliant Tool Server (`FastMCP`):** Exposes three domain-isolated retrieval tools (`troubleshooting_search`, `manual_search`, `warranty_search`) usable by both the FastAPI orchestrator and external MCP clients (e.g., Claude Desktop, Cursor).
- **High-Speed In-Memory Tool Dispatch:** Replaces subprocess MCP overhead with direct in-memory tool execution across the FastAPI backend, reducing end-to-end query latency by **84%**.
- **Metadata-Filtered Semantic Retrieval:** Indexes 500-character chunks using `sentence-transformers/all-MiniLM-L6-v2` embeddings and ChromaDB `doc_type` metadata filters, achieving **~34 ms** semantic retrieval.
- **Grounded Local Generation & Guardrails:** Prompts **Qwen 2.5** (`Qwen/Qwen2.5-0.5B-Instruct`) strictly with the top-3 retrieved context chunks and out-of-scope intent classification to enforce response faithfulness and prevent hallucinations—running 100% locally without external LLM API keys.
- **REST API & Containerization:** FastAPI service with health checks, OpenAPI/Swagger docs, Docker Compose support with persistent ChromaDB volumes, and GitHub Actions CI across 10 test suites.

---

## System Architecture

```mermaid
flowchart TD
    subgraph Offline["1. Offline Ingestion (ingest.py)"]
        Docs["Source Docs<br/>(data/*.txt)"] --> Splitter["Text Splitter<br/>(500-char chunks)"]
        Splitter --> Embed1["all-MiniLM-L6-v2<br/>Embeddings"]
        Embed1 --> Chroma[("ChromaDB<br/>(./chroma_db)")]
    end

    subgraph Online["2. Real-Time Query Flow"]
        User["User / Client"] -->|"POST /query"| API["FastAPI Backend<br/>(main.py)"]
        API -->|"Intent Guardrails &<br/>In-Memory Tool Dispatch"| MCP["FastMCP Server<br/>(mcp_server.py)"]
        MCP -->|"troubleshooting_search<br/>manual_search<br/>warranty_search"| Tools["Retrieval Tools<br/>(metadata filter: doc_type)"]
        Tools -->|"Semantic Search (~34 ms, top-3)"| Chroma
        Chroma -->|"Top-3 Context Chunks"| MCP
        MCP -->|"Grounded Context"| LLM["Local LLM<br/>(Qwen/Qwen2.5-0.5B-Instruct)"]
        LLM -->|"Faithful Answer"| API
        API -->|"JSON Response"| User
    end
```

---

## MCP Tools Exposed

The FastMCP server (`mcp_server.py`) registers the following tools backed by `retrieval_tools.py`:

| Tool Name | Metadata Filter (`doc_type`) | Source File | Purpose |
| :--- | :--- | :--- | :--- |
| `troubleshooting_search` | `troubleshooting` | `data/troubleshooting.txt` | Diagnoses hardware/software issues and error states. |
| `manual_search` | `manual` | `data/product_manual.txt` | Retrieves specs, supported media, and setup instructions. |
| `warranty_search` | `warranty` | `data/warranty.txt` | Answers coverage, guarantee, and repair eligibility queries. |

---

## Getting Started

### 1. Prerequisites
- Python **3.10** or **3.11**
- Git
- Docker *(optional, for containerized deployment)*

### 2. Installation

```bash
git clone https://github.com/shravan3161/rag-mcp-knowledge-assistant.git
cd rag-mcp-knowledge-assistant

python -m venv venv
# Windows:
venv\Scripts\activate
# Linux / macOS:
source venv/bin/activate

pip install -r requirements.txt
```

### 3. Environment Configuration *(Optional)*

Copy `.env.example` to `.env` if you want to customize paths or model names:

```env
HOST=0.0.0.0
PORT=8000
CHROMA_DIR=./chroma_db
COLLECTION_NAME=multi_context_docs
EMBEDDING_MODEL_NAME=sentence-transformers/all-MiniLM-L6-v2
LLM_MODEL_NAME=Qwen/Qwen2.5-0.5B-Instruct
```

### 4. Vector Store Ingestion

Index the documents in `data/` into ChromaDB before starting the server:

```bash
python ingest.py
```

---

## Running the Application

### Option A: FastAPI REST Server

```bash
uvicorn main:app --reload --host 0.0.0.0 --port 8000
```

- **Swagger UI:** `http://localhost:8000/docs`
- **Health Check:** `GET http://localhost:8000/health`

**Example Query:**
```bash
curl -X POST "http://localhost:8000/query" \
     -H "Content-Type: application/json" \
     -d '{"query": "What type of paper does the printer support?"}'
```

**Example Response:**
```json
{
  "query": "What type of paper does the printer support?",
  "tool_used": "manual_search",
  "answer": "Plain paper, recycled paper, glossy photo paper, and envelopes.",
  "status": "success"
}
```

### Option B: Standalone MCP Server (Claude Desktop / Cursor)

Run the FastMCP server directly over `stdio`:

```bash
python mcp_server.py
```

Or connect it to any MCP-compatible client using `mcp_config.example.json`:

```json
{
  "mcpServers": {
    "rag-knowledge-assistant": {
      "command": "python",
      "args": ["mcp_server.py"]
    }
  }
}
```

---

## Docker Deployment

### Using Docker Compose (Recommended)
```bash
docker compose up --build
```

### Using Docker CLI
Build and run the container with persistent ChromaDB storage:

```bash
# Build the Docker image
docker build -t rag-mcp-assistant .

# Run the container with a persistent volume for the vector database
docker run -p 8000:8000 -v chroma_data:/app/chroma_db rag-mcp-assistant
```

---

## Testing & CI

The `tests/` directory contains **10 test modules** covering ingestion, embeddings, ChromaDB storage, filtered/multi-context retrieval, MCP client-server communication, tool routing, and answer generation:

```bash
python -m unittest discover tests
```

GitHub Actions (`.github/workflows/ci.yml`) automatically runs `python ingest.py` followed by `python -m unittest discover tests` on every push and pull request to `main`.

---

## Project Structure

```text
rag-mcp-knowledge-assistant/
├── .github/workflows/ci.yml      # GitHub Actions CI pipeline
├── data/                         # Domain knowledge base documents
│   ├── product_manual.txt
│   ├── troubleshooting.txt
│   └── warranty.txt
├── tests/                        # 10 unit & integration test suites
│   ├── test_chromadb.py
│   ├── test_embeddings.py
│   ├── test_filtered_retrieval.py
│   ├── test_generation.py
│   ├── test_ingestion.py
│   ├── test_mcp_client.py
│   ├── test_multi_context_retrieval.py
│   ├── test_multidoc.py
│   ├── test_retrieval.py
│   └── test_tools.py
├── Dockerfile                    # Container build with pre-indexed ChromaDB
├── docker-compose.yml            # Multi-container & volume orchestration
├── .env.example                  # Environment variable template
├── generate_answer.py            # Local Qwen 2.5 prompt & generation logic
├── ingest.py                     # Document chunking & ChromaDB indexing
├── main.py                       # FastAPI endpoints (/health, /query)
├── mcp_config.example.json       # Sample MCP client configuration
├── mcp_server.py                 # FastMCP server & domain tool definitions
├── rag_mcp_pipeline.py           # Tool router, guardrails & in-memory dispatcher
├── retrieval_tools.py            # ChromaDB metadata-filtered search functions
├── requirements.txt              # Python dependencies
└── README.md                     # Project documentation
```
