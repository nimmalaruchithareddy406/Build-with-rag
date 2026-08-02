# Build with RAG Workshop

A production-style **Retrieval-Augmented Generation (RAG)** application that answers questions from an organization's internal knowledge base. Built as a hands-on workshop to teach the complete RAG pipeline — from document ingestion to grounded answer generation.

---

## Features

- **Multi-format Document Support** — PDF, DOCX, Markdown, CSV, JSON
- **Metadata Enrichment** — Automatic extraction of department, document type, language, and source
- **Intelligent Chunking** — Recursive character text splitting with configurable size and overlap
- **Semantic Search** — Dense vector embeddings via Sentence Transformers
- **Query Understanding** — LLM-powered metadata filter extraction from natural language queries
- **Context Augmentation** — RAG prompt construction with retrieved context and grounding instructions
- **Grounded Answers** — LLM responses with source citations and hallucination guardrails
- **Evaluation** — RAGAS metrics (Faithfulness, Answer Relevancy, Context Utilization) for pipeline quality
- **Observability** — Langfuse integration for end-to-end request tracing and monitoring
- **Structured Logging** — JSON-formatted logs for every pipeline stage

---

## Tech Stack

| Layer | Technology |
|---|---|
| **Language** | Python 3.11.x |
| **LLM** | [Groq](https://console.groq.com) — `llama-3.3-70b-versatile` (default) |
| **Embeddings** | [Sentence Transformers](https://www.sbert.net) — `all-MiniLM-L6-v2` (384 dim) |
| **Vector Database** | [Qdrant](https://qdrant.tech) (in-memory, no server required) |
| **Framework** | [LangChain](https://www.langchain.com) (text splitting) |
| **Evaluation** | [RAGAS](https://docs.ragas.io) |
| **Observability** | [Langfuse](https://langfuse.com) |
| **UI** | [Streamlit](https://streamlit.io) |
| **Config** | Pydantic Settings + python-dotenv |

---

## Getting Started

### Prerequisites

- Python 3.11.x
- A [Groq API key](https://console.groq.com/keys) (free tier available)

### 1. Clone the repository

```bash
git clone https://github.com/csi-vnrvjiet/build-with-rag-workshop.git
cd build-with-rag-workshop
```

### 2. Create a virtual environment

```bash
python -m venv venv

# Windows
venv\Scripts\activate

# Linux / macOS
source venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure environment variables

```bash
# Copy the example and fill in your keys
cp .env.example .env
```

Edit `.env` with your API keys:

| Variable | Required | Description |
|---|---|---|
| `GROQ_API_KEY` | **Yes** | Get from [console.groq.com/keys](https://console.groq.com/keys) |
| `GEMINI_API_KEY` | No | Fallback LLM for query understanding ([aistudio.google.com](https://aistudio.google.com/app/apikey)) |
| `OPENAI_API_KEY` | No | Required only for RAGAS evaluation metrics |
| `LANGFUSE_PUBLIC_KEY` | No | Get from [langfuse.com](https://langfuse.com) |
| `LANGFUSE_SECRET_KEY` | No | Get from [langfuse.com](https://langfuse.com) |
| `LANGFUSE_HOST` | No | Defaults to `https://cloud.langfuse.com` |

---

## Project Structure

```
build-with-rag-workshop/
├── app.py                          # Main RAG pipeline orchestrator (CLI entry point)
├── config.py                       # Pydantic-based configuration management
├── requirements.txt                # Python dependencies
├── .env.example                    # Environment variable template
├── .gitignore
│
├── data/                           # Sample enterprise knowledge base
│   ├── HR/                         # employee_handbook.md, leave_policy.md
│   ├── IT/                         # vpn_setup.md, laptop_troubleshooting.md, printer_setup.md
│   ├── Engineering/                # api_reference.json, deployment_guide.md
│   └── Company/                    # faq.md, holidays.csv
│
├── ingestion/                      # Phase 1 — Document loading
│   ├── loaders.py                  # Format-specific loaders (PDF, DOCX, MD, CSV, JSON)
│   └── parser.py                   # Directory traversal & Document normalization
│
├── metadata/                       # Phase 2 — Metadata enrichment
│   └── metadata_manager.py         # Department, doc type, language extraction
│
├── chunking/                       # Phase 3 — Text chunking
│   └── splitter.py                 # RecursiveCharacterTextSplitter wrapper
│
├── embeddings/                     # Phase 4 — Embedding generation
│   └── embedder.py                 # Sentence Transformer encoding
│
├── vectordb/                       # Phase 5 — Vector storage
│   └── qdrant_client.py            # Qdrant collection management & search
│
├── retrieval/                      # Phases 6–7 — Query understanding & retrieval
│   ├── query_understanding.py      # LLM-based metadata filter extraction
│   └── retriever.py                # End-to-end retrieval pipeline
│
├── prompting/                      # Phase 8 — Prompt construction
│   └── prompt_builder.py           # RAG prompt assembly with context & instructions
│
├── generation/                     # Phase 9 — Answer generation
│   └── llm.py                      # Groq LLM client
│
├── evaluation/                     # Phase 10 — Pipeline evaluation
│   └── ragas_eval.py               # RAGAS metrics (faithfulness, relevancy, etc.)
│
├── observability/                  # Phase 11 — Tracing & monitoring
│   └── langfuse.py                 # Langfuse trace, span, and generation logging
│
├── rag_logging/                    # Structured logging
│   └── logger.py                   # JSON log formatter & per-phase log helpers
│
├── ui/                             # Web interface
│   └── streamlit_app.py            # Streamlit chat UI with ingestion & query
│
└── utils/                          # Utilities (placeholder)
```

## Usage

### Command Line

**Ingest documents into the vector database:**

```bash
python app.py --ingest
```

**Ask a question:**

```bash
python app.py --query "How many annual leave days do employees get?"
```

**Custom data directory:**

```bash
python app.py --ingest --data-dir /path/to/documents
```

**Adjust retrieval count:**

```bash
python app.py --query "What is the VPN setup process?" --top-k 3
```

### Streamlit Web UI

```bash
streamlit run ui/streamlit_app.py
```

The UI provides:
-  Chat interface for natural language questions
-  Expandable retrieved context chunks with relevance scores
-  Response time metrics
-  Adjustable Top-K slider in the sidebar
-  Example question buttons for quick exploration
-  Knowledge base stats (document count, vector dimensions)

### Running Individual Phases

Each module includes a `__main__` block for standalone testing:

```bash
# Phase 1: Document ingestion
python -m ingestion.parser

# Phase 2: Metadata enrichment
python -m metadata.metadata_manager

# Phase 3: Chunking
python -m chunking.splitter

# Phase 4: Embedding generation
python -m embeddings.embedder

# Phase 5: Vector storage
python -m vectordb.qdrant_client

# Phase 6: Query understanding
python -m retrieval.query_understanding

# Phase 7: Retrieval
python -m retrieval.retriever

# Phase 8: Prompt building
python -m prompting.prompt_builder

# Phase 9: Answer generation
python -m generation.llm

# Phase 10: Evaluation
python -m evaluation.ragas_eval

# Phase 11: Observability
python -m observability.langfuse
```

---

## Pipeline Stages

The RAG pipeline is organized into 11 sequential phases:

### Phase 1 · Document Ingestion

Loads documents from multiple formats (PDF, DOCX, MD, CSV, JSON) and normalizes them into unified `Document` objects with content, source path, and page number.

```
Loading employee_handbook.md → Pages: 1 | Characters: 3,538 | Status: ✓
Loading api_reference.json   → Pages: 1 | Characters: 10,812 | Status: ✓
```

### Phase 2 · Metadata Enrichment

Attaches structured metadata by analyzing folder paths and file extensions:
- **Department**: inferred from folder name (HR, IT, Engineering, Company)
- **Document type**: mapped from extension (PDF, Document, Markdown, Spreadsheet, Data)
- **Language**: detected (defaults to English)

### Phase 3 · Chunking

Splits documents using LangChain's `RecursiveCharacterTextSplitter` with configurable size and overlap. Each chunk inherits the parent document's metadata.

```
Chunk Size: 500 | Overlap: 100 | Generated Chunks: ~74
```

### Phase 4 · Embedding Generation

Converts text chunks into 384-dimensional vector embeddings using Sentence Transformers (`all-MiniLM-L6-v2`). Batch-encodes with a progress bar.

```
Model: all-MiniLM-L6-v2 | Dimensions: 384 | Chunks Embedded: 74
```

### Phase 5 · Vector Storage

Stores vectors and payload metadata in a Qdrant collection using cosine similarity. Runs in-memory by default — no external server required.

```
Collection: enterprise_docs | Vectors Stored: 74 | Distance: Cosine
```

### Phase 6 · Query Understanding

Uses the LLM to analyze user queries and extract metadata filters (department, document type) when keywords suggest a specific scope. Falls back to unfiltered search for general queries.

```
Query: "What is the HR leave policy?" → Filters: { department: "HR" }
Query: "Tell me about the company"    → Filters: {} (no filters applied)
```

### Phase 7 · Retrieval

Embeds the user query, applies extracted metadata filters, and performs cosine similarity search against the vector database. Returns the top-K most relevant chunks with scores.

```
Top K: 5 | Filter: department = HR
  Chunk 21 — Score: 0.94 | Source: leave_policy
  Chunk  8 — Score: 0.89 | Source: employee_handbook
```

### Phase 8 · Context Augmentation

Assembles the full RAG prompt by combining the user question, retrieved context chunks (with source, page, and score annotations), and grounding instructions that enforce factual, citation-backed answers.

### Phase 9 · Answer Generation

Sends the augmented prompt to the Groq LLM (`llama-3.3-70b-versatile` by default). Logs token usage and latency.

```
Model: llama-3.3-70b-versatile | Prompt Tokens: 1,240 | Completion: 181 | Latency: 0.8s
```

### Phase 10 · Evaluation

Measures RAG pipeline quality using RAGAS metrics. Requires an OpenAI API key.

| Metric | Description |
|---|---|
| **Faithfulness** | Are answers grounded in the retrieved context? |
| **Answer Relevancy** | Does the answer address the question? |
| **Context Utilization** | Is the retrieved context used effectively? |
| **Context Precision** | Are retrieved chunks relevant? (requires ground truth) |
| **Context Recall** | Is all necessary context retrieved? (requires ground truth) |

### Phase 11 · Observability

Traces the complete request lifecycle using Langfuse:
- Full trace per query (retrieval span + generation span)
- Retrieved chunks with scores
- Prompt and response content
- Token usage and latency
- Session-level grouping

---

## Sample Knowledge Base

The project ships with a realistic enterprise knowledge base across 4 departments:

| Department | Documents | Format |
|---|---|---|
| **HR** | Employee Handbook, Leave Policy | Markdown |
| **IT** | VPN Setup Guide, Laptop Troubleshooting, Printer Setup | Markdown |
| **Engineering** | API Reference, Deployment Guide | JSON, Markdown |
| **Company** | FAQ, Holiday Calendar | Markdown, CSV |

---

## Configuration

All settings are managed via `config.py` (Pydantic Settings) and can be overridden through environment variables or `.env`:

| Category | Variables | Defaults |
|---|---|---|
| **LLM** | `LLM_MODEL`, `LLM_TEMPERATURE` | `llama-3.3-70b-versatile`, `0.7` |
| **Embeddings** | `EMBEDDING_MODEL`, `EMBEDDING_DEVICE` | `all-MiniLM-L6-v2`, `cpu` |
| **Chunking** | `CHUNK_SIZE`, `CHUNK_OVERLAP` | `500`, `100` |
| **Retrieval** | `TOP_K` | `5` |
| **Qdrant** | `QDRANT_HOST`, `QDRANT_PORT` | `localhost`, `6333` |

---

## Development

### Adding New Document Types

1. Add a static loader method in `ingestion/loaders.py`
2. Register the new extension in `DocumentLoader.load_document()`

### Adding New Metadata Fields

1. Add extraction logic in `metadata/metadata_manager.py`
2. Update the `enrich_document()` method to include the new field

### Adding New Evaluation Metrics

1. Import additional RAGAS metrics in `evaluation/ragas_eval.py`
2. Add them to the `metrics` list in the `evaluate()` method

### Switching the LLM Provider

The project uses Groq by default. To switch providers:

1. Update `generation/llm.py` with the new client SDK
2. Update `retrieval/query_understanding.py` (also uses the LLM for filter extraction)
3. Set the corresponding API key in `.env`

---

## Troubleshooting

**Import errors:**
- Ensure the virtual environment is activated
- Run `pip install -r requirements.txt`

**Embedding model download issues:**
- The model downloads automatically on first run (~90 MB for `all-MiniLM-L6-v2`)
- Ensure an internet connection is available

**Qdrant connection issues:**
- Default mode is **in-memory** — no external server needed
- For persistent storage: `docker run -p 6333:6333 qdrant/qdrant`

**Groq API errors:**
- Verify `GROQ_API_KEY` is set in `.env`
- Get a free key from [console.groq.com/keys](https://console.groq.com/keys)
- Check rate limits on the Groq dashboard

**RAGAS evaluation not running:**
- RAGAS requires `OPENAI_API_KEY` to be set (it uses OpenAI for metric computation)
- Without it, the evaluator setup is verified but metrics won't execute

**Langfuse tracing disabled:**
- Set both `LANGFUSE_PUBLIC_KEY` and `LANGFUSE_SECRET_KEY` in `.env`
- Tracing is optional; the pipeline works without it

---

## License

This project is for educational and workshop purposes.

## Acknowledgments

- [Groq](https://groq.com) — Ultra-fast LLM inference
- [Sentence Transformers](https://www.sbert.net) — Embedding models
- [Qdrant](https://qdrant.tech) — Vector database
- [LangChain](https://www.langchain.com) — Text splitting utilities
- [RAGAS](https://docs.ragas.io) — RAG evaluation framework
- [Langfuse](https://langfuse.com) — LLM observability
- [Streamlit](https://streamlit.io) — Web UI framework
