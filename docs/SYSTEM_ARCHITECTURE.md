# System architecture

The platform is a local document knowledge application for one operator. It turns reviewed documents into a searchable corpus and can generate a response using retrieved passages as evidence. Documents remain in local SQLite storage and inference runs on local model checkpoints. Ingesting documents updates the index; it does not train or fine-tune Qwen.

The diagram separates responsibilities for clarity. The API, ingestion, retrieval, citation checks and model runtime are Python code in the same application process, rather than independently deployed services. The browser runs the React interface. There is no external inference API, MCP server, message broker or hosted vector database in this implementation.

## Component and data-flow diagram

```mermaid
%%{init: {'theme': 'default'}}%%
flowchart TD
    User["User"]

    subgraph Frontend["Frontend · Browser"]
        UI["React UI<br/>Ask · Ingest · Review"]
    end

    subgraph Backend["Backend · FastAPI / Uvicorn"]
        Static["Static frontend assets"]
        API["REST API"]
        Ingest["Document ingestion<br/>Plain text or selectable-text PDF"]
        Extract["pypdf extraction<br/>Filename and physical page numbers"]
        Chunk["Overlapping text chunking"]
        Review["Publication workflow<br/>Draft → Published → Archived"]
        Retrieve["Published-chunk retrieval<br/>Exact vector similarity search"]
        Citations["Citation ID validation<br/>Verified references or unverified response"]
    end

    subgraph Models["Local Model Runtime · Python"]
        Embed["Multilingual E5 embeddings<br/>Sentence Transformers / PyTorch"]
        Rerank["Multilingual cross-encoder reranking<br/>Sentence Transformers / PyTorch"]
        Qwen["Qwen2.5-0.5B-Instruct<br/>Transformers / PyTorch"]
    end

    subgraph Data["Local Data Layer"]
        DB[("SQLite<br/>Document metadata and versions<br/>Publication state · Chunks · Page numbers<br/>Embedding vectors")]
        Cache[("Hugging Face model cache")]
    end

    subgraph External["External Services · Optional Setup"]
        HF["Hugging Face Hub"]
    end

    subgraph Delivery["Build and Deployment"]
        Build["esbuild frontend build"]
        CI["GitHub Actions<br/>Build · Unit tests · Compose validation"]
        Docker["Optional Docker Compose<br/>One application container<br/>Document and model-cache volumes"]
    end

    User -->|"Enter question, upload or review"| UI
    UI -->|"HTTP GET · HTML / JS / CSS"| Static
    UI -->|"HTTP REST · JSON or multipart upload<br/>Loopback interface"| API

    API -->|"POST /api/documents or /api/documents/pdf"| Ingest
    Ingest -->|"PDF bytes · Original file not retained"| Extract
    Extract -->|"Extracted text and page metadata"| Chunk
    Ingest -->|"Pasted plain text"| Chunk
    Chunk -->|"Passage text"| Embed
    Embed -->|"Normalized vectors"| Ingest
    Ingest -->|"SQL INSERT · Draft metadata and chunks"| DB

    API -->|"GET document versions · PATCH publication state"| Review
    Review -->|"SQL SELECT / UPDATE<br/>Publish version and archive predecessor"| DB

    API -->|"POST /api/search<br/>POST /api/ask repeats retrieval"| Retrieve
    Retrieve -->|"Query text"| Embed
    Embed -->|"Normalized query vector"| Retrieve
    DB -->|"SQL SELECT · Published chunks and vectors"| Retrieve
    Retrieve -->|"Question and similarity-filtered candidates"| Rerank
    Rerank -->|"Ranked passages · Search response"| API
    Rerank -->|"For /api/ask · Question and selected passages"| Qwen
    Qwen -->|"Generated text and inference metrics"| Citations
    Citations -->|"JSON · Response, source references and metrics"| API
    API -->|"HTTP JSON · Passages and optional AI response"| UI

    Cache -->|"Load cached checkpoints on demand"| Embed
    Cache -->|"Load cached checkpoints on demand"| Rerank
    Cache -->|"Load cached checkpoint on demand"| Qwen
    HF -.->|"HTTPS download · Explicitly enabled only"| Cache

    CI -->|"Run npm build"| Build
    Build -->|"Write dist assets"| Static
    CI -->|"Validate Compose configuration"| Docker
    Docker -.->|"Run FastAPI and local models"| API
    Docker -.->|"Mount persistent data volume"| DB
    Docker -.->|"Mount persistent model volume"| Cache

    classDef frontend fill:#dbeafe,stroke:#2563eb,color:#111827;
    classDef backend fill:#dcfce7,stroke:#16a34a,color:#111827;
    classDef database fill:#ffedd5,stroke:#ea580c,color:#111827;
    classDef external fill:#f3e8ff,stroke:#9333ea,color:#111827;
    class User,UI frontend;
    class Static,API,Ingest,Extract,Chunk,Review,Retrieve,Citations,Embed,Rerank,Qwen,Build,Docker backend;
    class DB,Cache database;
    class HF,CI external;
```

## Architecture layers

| Layer | Implemented responsibility |
|---|---|
| Frontend | React provides Ask, Ingest and Review views. esbuild produces static JavaScript and CSS served by FastAPI. |
| Backend | FastAPI exposes REST endpoints, accepts text and multipart PDF uploads, manages publication state and coordinates retrieval and inference. Uvicorn runs the application. |
| Local model runtime | Sentence Transformers and PyTorch run multilingual E5 embeddings and a multilingual cross-encoder. Transformers and PyTorch run Qwen generation. |
| Data layer | SQLite stores document versions, metadata, chunk text, embedding vectors and optional PDF page metadata. A separate Hugging Face cache holds model checkpoints. |
| External services | Hugging Face supplies checkpoints only when downloads are explicitly enabled. GitHub Actions runs verification; neither service receives the local corpus as part of the implemented inference flow. |
| Deployment | The application can run directly with Python or in one Docker Compose application container with persistent document and model-cache volumes. |

## Ingestion and publication

1. The operator pastes text or uploads a PDF with selectable text through React. The browser sends JSON to `POST /api/documents` or multipart form data to `POST /api/documents/pdf`.
2. For PDFs, pypdf extracts each page separately. The ingestion path checks file size, page count and extracted text limits, and rejects unsupported uploads. It retains the filename and physical page numbers, but does not save the original PDF.
3. Text is divided into overlapping chunks. PDF chunks stay within their extracted page. The multilingual E5 model encodes the chunks into normalized embedding vectors.
4. SQLite saves a new draft version containing the slug, title, language, publication state and chunks. Reusing a slug creates another version in the same series.
5. The operator inspects the extracted chunks in Review before publishing. Publishing a version archives its previously published predecessor. Retrieval includes only published versions.

This publication workflow is a content-state gate for one local operator. It does not implement separate user accounts, permissions or approval roles.

## Search and optional AI response

The Ask view has one **Search documents** button and an **Include an AI response** checkbox, enabled by default.

The UI first calls `POST /api/search`. The backend embeds the question using E5, reads published vectors from SQLite and compares them with the query vector. This is an exact scan over stored vectors, not a separate vector-search service. Up to eight candidates passing the similarity threshold are reranked by the cross-encoder; up to four passing its relevance threshold are returned as inspectable passages. Retrieval searches the published corpus across document languages.

With the checkbox cleared, the flow ends after search, without loading Qwen. With the checkbox enabled and passages available, the UI calls `POST /api/ask`. That endpoint currently repeats retrieval before passing the question and selected passages to Qwen. It does not reuse the first request's results. The UI keeps the search passages visible and places the response or generation status above them.

Qwen receives numbered evidence and instructions to answer from those sources in the selected language. English, Spanish and French are offered by the interface; language compliance and answer quality depend on the model. If retrieval finds no qualifying evidence, generation is skipped. Empty output, explicit model abstention and citation-only output are handled separately from substantive responses.

## Source attribution and response limits

The backend assigns request-scoped labels such as `[S1]` to the passages supplied to Qwen. It checks the labels in the generated response and maps accepted references to the exact retrieved document version and chunk. Source cards show the document title, language, version and chunk number, or physical PDF page number and filename.

Substantive responses with missing or invalid references remain visible as **unverified responses**, with a warning and no validated citations. Valid citation IDs establish which passages were referenced; they do not prove the response is factually supported. There is no claim-level entailment checker. Document instructions and generated output remain untrusted, and human verification is required.

## Runtime and deployment

The default local address is `http://127.0.0.1:8769`. The same origin serves the frontend assets and REST endpoints; the application does not use GraphQL or WebSockets. Docker Compose binds the host port to loopback and mounts named volumes for SQLite data and model checkpoints. The Docker image packages the frontend and Python application together.

Models load on demand and remain resident after use. CPU is the default device, and the engine serializes encoding, reranking and generation operations with an in-process lock. Search avoids Qwen generation but still requires the embedding and reranking models. Memory and latency depend on which models have loaded and the size of the corpus; this architecture does not provide worker scaling or a strict memory budget.

Checkpoint loading defaults to cache-only operation. Setting `HUB_ALLOW_DOWNLOAD=1` explicitly enables downloads during setup. No cloud inference is configured. Model revisions are not pinned, and local storage is not encrypted by the application.

## Verification and scope

GitHub Actions builds the frontend, runs unit tests using controlled model doubles and validates Docker Compose configuration. A separate real-model evaluation uses synthetic documents to exercise retrieval and response quality, source references, abstention, prompt injection, latency, token counts and process memory. These checks are limited evaluations, not a guarantee of model correctness. CI does not deploy the application, and Compose configuration validation does not prove a successful container deployment.

The implemented scope is a local MVP for small corpora. OCR, authentication, reviewer roles, tenant isolation, audit logging, approximate nearest-neighbour indexing, claim-level verification and production scaling are not implemented.

See [Architecture and request flow](ARCHITECTURE.md) for endpoint and pipeline details, and [Threat model](THREAT_MODEL.md) for trust boundaries, current controls and remaining security risks.
