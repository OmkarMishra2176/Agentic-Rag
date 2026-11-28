# Enterprise IT Support Agentic RAG Copilot

An example enterprise IT support assistant that answers questions using an organization's documents, then falls back to web search when the internal evidence is not strong enough. It combines retrieval-augmented generation (RAG) with a LangGraph workflow, a FastAPI service, and a small browser interface.

## What it does

- Accepts natural-language IT support questions in the web interface or through an API.
- Routes greetings to a short direct response and IT questions to the private knowledge base.
- Retrieves relevant document chunks from Pinecone using Hugging Face sentence embeddings.
- Grades retrieved evidence before generating an answer.
- Uses Tavily web search when internal evidence is insufficient; retries with a rewritten query up to the configured limit.
- Returns the answer, source label, citations, and a trace of the workflow.
- Accepts knowledge documents for indexing and records query/source/trace data in a local SQLite audit database.

This is a starter project, not a production-ready service. Review the security and data-handling notes below before using real company information.

## How the RAG workflow works

```mermaid
flowchart TD
    A[Question] --> B[Groq: classify question]
    B -->|Greeting or casual| C[Direct response]
    B -->|IT support| D[Embed question]
    D --> E[Retrieve top-k chunks from Pinecone]
    E --> F[Groq: grade private evidence]
    F -->|Sufficient| G[Generate answer from company KB]
    F -->|Insufficient| H[Tavily web search]
    H --> I[Groq: grade web evidence]
    I -->|Sufficient| J[Generate answer from web evidence]
    I -->|Weak and retries remain| K[Rewrite query]
    K --> D
    I -->|Weak and no retries remain| L[Return insufficient-evidence response]
```

The workflow is implemented in `app/rag/workflow.py`; its state and structured routing/grading schemas are in `app/rag/state.py`. The private-KB path uses the configured embedding model and Pinecone namespace. The LLM is configured through `GROQ_MODEL`, and the web fallback uses Tavily.

## Architecture

| Area | Implementation |
| --- | --- |
| Web UI | HTML template, CSS, and vanilla JavaScript in `templates/` and `static/` |
| Web/API server | FastAPI in `app/main.py` |
| Chat and upload endpoints | `app/api/__init__.py` |
| Agent workflow | LangGraph in `app/rag/workflow.py` |
| Embeddings and vector search | Hugging Face embeddings and Pinecone in `app/rag/vectorstore.py` |
| Document loading and chunking | LangChain loaders and text splitters in `app/services/ingestion.py` |
| Query audit | SQLite in `app/services/audit.py` |
| Sample knowledge documents | `data/sample_kb/` |

## Requirements

- Python version compatible with the pinned packages in `requirements.txt`.
- A Groq API key for routing, evidence grading, and answer generation.
- A Pinecone API key and a Pinecone project with access to serverless indexes.
- A Tavily API key for web fallback when needed.
- Network access for provider APIs and the first-time Hugging Face model download.

The default embedding model is `BAAI/bge-base-en-v1.5` (768 dimensions). The Pinecone index is created automatically if it does not exist.

## Set up locally

From PowerShell in the repository root:

```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

Create a `.env` file in the repository root. Do not commit this file or put real credentials in source control:

```dotenv
GROQ_API_KEY=your-groq-api-key
GROQ_MODEL=llama-3.3-70b-versatile
TAVILY_API_KEY=your-tavily-api-key

PINECONE_API_KEY=your-pinecone-api-key
PINECONE_INDEX_NAME=agentic-rag-it-support
PINECONE_NAMESPACE=company-it-kb

EMBEDDING_MODEL=BAAI/bge-base-en-v1.5
TOP_K=4
MAX_RETRIES=1
ADMIN_API_KEY=replace-this-with-a-long-random-secret
```

`GROQ_MODEL` can be set to a model available to your Groq account. The application currently defaults to `llama-3.3-70b-versatile`. `TOP_K` controls the number of retrieved chunks; `MAX_RETRIES` controls query rewrites after weak web evidence.

> **Important:** `ADMIN_API_KEY` defaults to `change-me` if it is not configured. Set a strong value before using the document upload endpoint.

## Add and index knowledge

### Index the included sample knowledge base

After configuring Pinecone and the embedding model:

```powershell
python ingest_sample_kb.py
```

The script loads files from `data/sample_kb/`, splits them into overlapping chunks, embeds the chunks, and writes them to the configured Pinecone namespace.

### Upload a document

The web UI provides an upload dialog. The API accepts `.pdf`, `.txt`, `.docx`, `.md`, `.csv`, and `.json` files. The browser file picker currently advertises PDF, TXT, Markdown, and DOCX; add CSV and JSON to its `accept` attribute in `templates/index.html` to expose those types in the dialog. Uploads are saved under the configured `UPLOAD_DIR` before they are parsed and indexed.

The upload endpoint requires the configured admin key:

```powershell
curl.exe -X POST "http://127.0.0.1:8000/api/ingest" `
  -H "X-Admin-Key: your-admin-key" `
  -F "file=@.\data\sample_kb\company_it_handbook.md"
```

The response includes the stored filename, number of chunks, and number of vector IDs created.

## Run the application

```powershell
python run.py
```

Open [http://127.0.0.1:8000](http://127.0.0.1:8000). The server uses Uvicorn with reload enabled for local development.

## API

### `GET /api/health`

Returns a simple health response:

```json
{
  "status": "ok",
  "service": "Enterprise IT Support Agentic RAG Copilot"
}
```

### `POST /api/chat`

Request:

```http
Content-Type: application/json
```

```json
{
  "question": "How do I connect to the company VPN?"
}
```

The question must contain between 2 and 3,000 characters. The response includes:

- `answer`: generated response.
- `source_used`: for example, `private_kb`, `web_search`, `direct`, or `insufficient_evidence`.
- `citations`: source titles and, for web sources, URLs.
- `trace`: LangGraph routing, retrieval, grading, retry, and answer-generation steps.
- `rewritten_query`: the query used after any rewrite.

PowerShell example:

```powershell
$body = @{ question = "How do I connect to the company VPN?" } | ConvertTo-Json
Invoke-RestMethod -Method Post `
  -Uri "http://127.0.0.1:8000/api/chat" `
  -ContentType "application/json" `
  -Body $body
```

### `POST /api/ingest`

Accepts a multipart form upload with a `file` field and requires the `X-Admin-Key` header. Unsupported file extensions return HTTP 400; an incorrect admin key returns HTTP 401.

## Configuration reference

Settings are defined in `app/core/config.py` and loaded from the root `.env` file or environment variables.

| Variable | Purpose | Default |
| --- | --- | --- |
| `GROQ_API_KEY` | Groq authentication | Empty; required for chat |
| `GROQ_MODEL` | Groq chat model name | `llama-3.3-70b-versatile` |
| `TAVILY_API_KEY` | Web fallback search | Empty; required if fallback runs |
| `PINECONE_API_KEY` | Pinecone authentication | Empty; required for retrieval/indexing |
| `PINECONE_INDEX_NAME` | Pinecone index | `database-agentic-rag` |
| `PINECONE_NAMESPACE` | Namespace for this knowledge collection | `company-it-kb` |
| `EMBEDDING_MODEL` | Hugging Face embedding model | `BAAI/bge-base-en-v1.5` |
| `TOP_K` | Number of chunks retrieved | `4` |
| `MAX_RETRIES` | Query rewrite retries | `1` |
| `ADMIN_API_KEY` | Authorizes document uploads | `change-me` |
| `UPLOAD_DIR` | Location for uploaded documents | `uploads/` |
| `AUDIT_DB_PATH` | SQLite query audit location | `data/audit.db` |

The Pinecone serverless index is currently created in AWS `us-east-1` with cosine similarity. Its dimension is derived from the configured embedding model.

## Adapting the project

To turn this example into a RAG assistant for another organization or domain:

1. **Prepare the knowledge.** Add trusted documents and remove obsolete or duplicate material.
2. **Choose the document formats.** Extend `SUPPORTED` and `load_file()` in `app/services/ingestion.py` when adding a loader. Update the browser file input's `accept` attribute in `templates/index.html` to match.
3. **Set the embedding model.** Configure `EMBEDDING_MODEL` and ensure its vector dimension matches the Pinecone index. Re-index documents after changing embedding models.
4. **Update the routing and grounding instructions.** Edit the prompts and route criteria in `app/rag/workflow.py` for your domain.
5. **Tune retrieval.** Adjust `TOP_K`, chunk size, and overlap in `app/services/ingestion.py`; evaluate with representative questions rather than relying on a few demos.
6. **Review fallback behavior.** Configure Tavily and adjust the evidence grading, rewrite limit, or fallback policy to fit your requirements.
7. **Protect the service.** Replace the default admin key, add appropriate authentication and authorization, validate and limit uploads, and configure deployment secrets outside source control.

## Data handling and operational notes

- Questions and workflow traces are written to `data/audit.db`; the browser chat itself is not a persistent conversation store.
- Uploaded files are written to `uploads/`. Treat this folder and the audit database according to your organization's retention and access policies.
- Retrieved document text is sent to Groq as context for evidence grading and answer generation. When web fallback runs, the query is sent to Tavily. Review provider terms and data policies before using confidential material.
- The upload endpoint uses a shared admin key and is not a substitute for user authentication or role-based access control.
- **Index mismatch warning:** if the configured Pinecone index already exists with a different vector dimension, `ensure_index()` deletes and recreates it. This removes the existing index data. Use a dedicated development index and verify the configured dimension before connecting an existing index.
- Re-running sample ingestion may add duplicate vectors; review or clear the development namespace when needed.
- The service is synchronous for chat and ingestion. For production, add rate limits, upload-size limits, robust error handling, monitoring, and a deployment configuration appropriate to your workload.

## Troubleshooting

| Symptom | Check |
| --- | --- |
| Chat reports a missing key | Confirm `GROQ_API_KEY` is present in the root `.env`, then restart the server. |
| Pinecone authentication or index errors | Verify `PINECONE_API_KEY`, index access, region, and embedding dimension. |
| Web fallback fails | Set a valid `TAVILY_API_KEY`; fallback is invoked when private evidence is weak. |
| No internal answer is found | Confirm documents were indexed into the same Pinecone index and namespace used by the app. |
| New CSS or JavaScript is not visible | Restart the server if needed, then hard-refresh the browser (`Ctrl+F5`). |
| Document upload returns 401 | Use the same `ADMIN_API_KEY` value configured for the server in the `X-Admin-Key` request header. |

