# Architecture

The AI Knowledge & Decision Support Platform is a single-user local application. The React UI and FastAPI routes share an origin. A Python worker loads three local model checkpoints on demand; no external inference endpoint is used.

```mermaid
%%{init: {'theme': 'default'}}%%
flowchart TD
    subgraph Frontend["Frontend"]
        UI["React: Ask, Ingest, Review"]
    end
    subgraph Backend["Backend and local model runtime"]
        API["FastAPI / Uvicorn"]
        Engine["PyTorch model engine"]
        E5["Multilingual E5 embeddings"]
        CE["Multilingual cross-encoder"]
        Qwen["Qwen 2.5 via Transformers"]
    end
    subgraph Data["Local data layer"]
        SQL[("SQLite: documents, chunks, vectors")]
        Cache[("Hugging Face model cache")]
    end
    UI <-->|"HTTP REST / JSON or multipart upload"| API
    API <-->|"SQL: document and vector operations"| SQL
    API -->|"Encode, rerank or generate"| Engine
    Engine -->|"Encode queries and passages"| E5
    Engine -->|"Score query-passage pairs"| CE
    Engine -->|"Generate from numbered evidence"| Qwen
    Cache -->|"Load local checkpoints"| Engine
    classDef frontend fill:#dbeafe,stroke:#2563eb,color:#111827;
    classDef backend fill:#dcfce7,stroke:#16a34a,color:#111827;
    classDef database fill:#ffedd5,stroke:#ea580c,color:#111827;
    classDef external fill:#f3e8ff,stroke:#9333ea,color:#111827;
    class UI frontend;
    class API,Engine,E5,CE,Qwen backend;
    class SQL,Cache database;
```

See [System architecture](SYSTEM_ARCHITECTURE.md) for the complete system diagram and [Threat model](THREAT_MODEL.md) for security controls and limitations.

## Ingestion and review

The browser posts a slug, title, locale and plain text (20–24,000 characters). The API splits whitespace-delimited words into 160-word windows with 30-word overlap. Sentence Transformers encodes each chunk with the E5 passage prefix and normalizes the output. SQLite stores document ID, slug, version, title, locale and state separately from ordered chunk text, vector JSON and embedding model ID. The transaction allocates a version and saves its chunks as a draft. The same slug represents one version series, including if a subsequent version changes locale.

Review displays stored chunks and allows the operator to publish or archive. Publishing a draft archives the previously published version for the same slug in the same transaction. Archived versions remain inspectable and cannot be republished directly. This is a state gate for one operator; it is not an identity or authorization boundary.

| Endpoint | Behavior |
|---|---|
| `GET /api/health` | Returns configured model identifiers, device and loaded model names. It does not preload models. |
| `GET /api/sources` | Lists metadata for all versions. |
| `POST /api/documents` | Embeds and saves a new draft version. |
| `GET /api/documents/{id}` | Returns version metadata and ordered chunks for review. |
| `PATCH /api/documents/{id}` | Publishes a draft or archives a version. |
| `POST /api/search` | Returns ranked published passages and retrieval latency without loading the answer model. |
| `POST /api/ask` | Retrieves, reranks and generates a cited answer or abstains. |

PDF uploads use `POST /api/documents/pdf` (multipart). The parser accepts selectable text up to 5 MiB, 50 pages, and 120,000 extracted characters. It chunks each page separately and stores the filename and one-based physical page number. Existing text records keep null PDF metadata. The original PDF is not retained.

## Retrieval and generation

```mermaid
%%{init: {'theme': 'default'}}%%
flowchart TD
    subgraph Frontend["Frontend"]
        Question["Question and requested response language"]
        Display["Display response above passages"]
    end
    subgraph Backend["API and local model runtime"]
        Encode["Encode question with E5 query prefix"]
        Scan["Exact vector similarity scan<br/>Keep up to eight qualifying chunks"]
        Rank["Cross-encode candidates<br/>Keep up to four qualifying passages"]
        SearchResult["Return ranked passages"]
        Optional{"Include an AI response?"}
        Generate["POST /api/ask repeats retrieval<br/>Qwen generates from numbered evidence"]
        Validate["Check citation IDs<br/>Mark invalid references as unverified"]
        Abstain["No qualifying evidence<br/>Return no passages or abstain"]
    end
    subgraph Data["Local data layer"]
        DB[("SQLite: published chunks<br/>Matching embedding model")]
    end
    Question -->|"HTTP POST /api/search · JSON"| Encode
    Encode -->|"Normalized query vector"| Scan
    DB -->|"SQL SELECT: published text and vectors"| Scan
    Scan -->|"Candidates meet similarity threshold"| Rank
    Scan -->|"No candidates meet threshold"| Abstain
    Rank -->|"Passages meet reranker threshold"| SearchResult
    Rank -->|"No passage meets threshold"| Abstain
    SearchResult -->|"HTTP JSON: ranked passages"| Optional
    Optional -->|"Yes: HTTP POST /api/ask · JSON"| Generate
    Optional -->|"No: display passages only"| Display
    Generate -->|"Generated text and source labels"| Validate
    Validate -->|"HTTP JSON: response, references and metrics"| Display
    Abstain -->|"HTTP JSON: empty results or localized abstention"| Display
    classDef frontend fill:#dbeafe,stroke:#2563eb,color:#111827;
    classDef backend fill:#dcfce7,stroke:#16a34a,color:#111827;
    classDef database fill:#ffedd5,stroke:#ea580c,color:#111827;
    classDef external fill:#f3e8ff,stroke:#9333ea,color:#111827;
    class Question,Display frontend;
    class Encode,Scan,Rank,SearchResult,Optional,Generate,Validate,Abstain backend;
    class DB database;
```

Normalized vectors are compared by dot product, with a default threshold of 0.72. Search scans published vectors across locales. The multilingual cross-encoder reorders up to eight candidates; up to four with a reranker score of at least 0 go to Qwen. Both thresholds are configurable and need calibration for larger corpora. Qwen uses its chat template, greedy decoding, PyTorch inference mode and a cap of 220 new tokens. A model exception at the API boundary may result in HTTP 503; the API does not silently switch to a different model or claim to have generated an answer.

The server checks request-scoped IDs such as `[S1]`. A substantive response with missing or unknown bracketed references is returned as an unverified response with a warning and no validated citations. Empty output, explicit model abstention and citation-only output do not become AI responses. For responses whose citation IDs pass validation, it joins those IDs to the exact document version and chunk used to build the prompt. The app does not check that every generated claim is entailed by the cited text. The answer locale is a model instruction rather than an enforced output validator.

## Runtime and verification

The front end is bundled by esbuild and served from `dist/` when the build exists at startup. The Dockerfile builds those assets in a Node stage, then serves them from a non-root Python container. Compose publishes the HTTP port to loopback and persists data and the model cache. The in-process model lock serializes inference operations; models remain resident after their first use. CPU is the default. SQLite and a linear vector scan are intentional choices for small local corpora.

Ask responses expose retrieval and total elapsed time, plus generation time, token counts and device when generation runs. The evaluation harness additionally records peak process RSS. CI verifies the frontend build, model-independent tests, and Compose configuration. No hosted service, continuous deployment, or production scaling configuration is included.

The Ask interface has one **Search documents** button and an **Include an AI response** checkbox (on by default). It first calls `/api/search`, renders the passages, and optionally calls `/api/ask`; that endpoint currently repeats retrieval. The AI response or generation status appears above the passages. Citation labels are added to matching retrieved passages only when validated.
