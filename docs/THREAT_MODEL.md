# Threat model

**Scope:** one trusted operator, local browser, local FastAPI/SQLite, and local model inference. Treat document content and model output as untrusted. The machine owner, app code, and installed model artifacts are in the trusted computing base.

## Trust boundaries and threat paths

The groups below show where data crosses trust boundaries, not enforced isolation. The local API has no authentication; publication review and prompt instructions are not security boundaries.

```mermaid
%%{init: {'theme': 'default'}}%%
flowchart TD
    subgraph Inputs["Untrusted inputs"]
        Documents["Documents and questions<br/>Prompt injection · Malformed PDFs"]
        Caller["Other local processes or browser requests<br/>Unauthorized access · Resource exhaustion"]
    end

    subgraph Machine["Local machine · Trusted operator and application code"]
        subgraph Browser["Browser interface"]
            UI["React<br/>Render source and response text as text"]
            Human["Human review<br/>Publish versions and verify answers"]
        end
        subgraph Backend["Application process · No model sandbox"]
            API["FastAPI<br/>Trusted hosts · Input and PDF limits"]
            Retrieval["Publication gate and retrieval<br/>Published versions · Relevance thresholds"]
            Models["Local model inference<br/>Quoted evidence · Ignore-document-instructions prompt<br/>No agent tools · Serialized inference"]
            Check["Citation ID checks<br/>Invalid or missing references marked unverified<br/>No factual entailment verification"]
        end
        subgraph Data["Local storage · Not encrypted by the application"]
            DB[("SQLite<br/>Document text · Metadata · Embeddings")]
            Cache[("Model checkpoint cache")]
        end
    end

    subgraph Supply["External model supply chain"]
        Hub["Hugging Face Hub<br/>Checkpoint integrity and provenance risk"]
    end

    Documents -->|"Paste text, PDF upload or question"| UI
    UI -->|"Loopback HTTP · JSON / multipart"| API
    Caller -.->|"Local HTTP · No authentication or rate limits"| API
    API -->|"Parameterized SQL · Save draft or update state"| DB
    Human -->|"Review chunks · Publish or archive"| UI
    API -->|"Search or request generation"| Retrieval
    DB -->|"SQL SELECT · Published chunks and vectors"| Retrieval
    Retrieval -->|"Question and selected evidence"| Models
    Models -->|"Untrusted generated text and source IDs"| Check
    Check -->|"HTTP JSON via API · Response and references"| UI
    UI -->|"Inspect response against retrieved passages"| Human
    Hub -.->|"HTTPS download · Explicitly enabled only"| Cache
    Cache -->|"Load local model artifacts"| Models

    classDef frontend fill:#dbeafe,stroke:#2563eb,color:#111827;
    classDef backend fill:#dcfce7,stroke:#16a34a,color:#111827;
    classDef database fill:#ffedd5,stroke:#ea580c,color:#111827;
    classDef external fill:#f3e8ff,stroke:#9333ea,color:#111827;
    class UI,Human frontend;
    class API,Retrieval,Models,Check backend;
    class DB,Cache database;
    class Documents,Caller,Hub external;
```

Model output remains untrusted even when its citation IDs are valid. Checkpoint loading does not provide a sandbox, and the application does not pin model revisions. Filesystem access, backups and logs can expose local data. The input and token limits constrain individual operations; they do not provide quotas or a hard execution deadline.

See [System architecture](SYSTEM_ARCHITECTURE.md) for the full component diagram and [Architecture and request flow](ARCHITECTURE.md) for implementation details.

## Risks, controls and remaining exposure

| Risk | Current control | Remaining exposure |
|---|---|---|
| Document attempts to override instructions | Only published chunks are retrieved; evidence and question are quoted as JSON strings, angle brackets are escaped to avoid literal chat delimiters, and the prompt instructs Qwen to ignore embedded instructions. The model has no tools or write access. | Prompt instructions are not a security boundary. The model can still repeat malicious content or cite it. Review the source and output. |
| Hallucinated or forged source | Exact version/chunk mapping; invalid or missing citation IDs produce a visibly unverified response without validated citations. Retrieval uses a similarity threshold. | Valid IDs do not imply factual entailment. The small model may answer incorrectly or decline relevant questions. |
| Browser injection and storage | React renders document text and output as text. SQL parameters separate untrusted values from queries. Loopback publishing and trusted host checks limit exposure. | No authentication, CSRF token, TLS, or per-user permissions. Anyone with local API access can inspect drafts or change publication state. |
| Sensitive corpus or prompts | No cloud inference. The cache-only default prevents runtime model downloads unless enabled. No application prompt history. | SQLite stores document text and embeddings unencrypted. Logs, filesystem access, and backups are outside the app’s controls. Only use cleared material. |
| Resource exhaustion or poisoned model artifacts | Input length, retrieval depth, and generation length are bounded; models are loaded from fixed identifiers and inference calls are serialized. | No quotas, rate limits, hard CPU deadline, or pinned checkpoint revisions. The SQLite scan and model memory use limit scale. Review model provenance and pin reviewed revisions before broader use. |

Production use would require identity, authenticated editorial roles, tenant isolation, audit logs, resource controls, model supply-chain controls, and measured grounding and security checks.
