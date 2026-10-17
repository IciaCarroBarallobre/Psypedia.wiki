# 🏗️ Architecture & Tech Stack

## Table of Contents

- [Architecture Overview](#architecture-overview)
- [System Components](#system-components)
- [Request Processing Flow](#request-processing-flow)
- [Sequence Diagram](#sequence-diagram)
- [Clinical Knowledge Ingestion](#clinical-knowledge-ingestion)
- [Backend Organization](#backend-organization)
- [Architectural Trade-offs](#architectural-trade-offs)
- [Implementation status](#implementation-status)

## Architecture Overview

This page describes the **target architecture for the complete MVP**, including
RAG over curated clinical references. The implementation status is recorded below.

A Vue browser client talks to a small Flask modular monolith inspired by ports and
adapters. Retrieval, prompting, and model communication remain separate backend
responsibilities.

```mermaid
flowchart LR
    User["Psychologist"] --> UI["Vue chat in the browser"]
    subgraph PsyPedia["PsyPedia"]
        subgraph Backend["Flask modular backend"]
            API["HTTP API"] --> Chat["Chat service"]
            Chat -->|"Ollama mode"| RAG["Retrieval and prompting"]
            Chat -->|"Mock mode"| Mock["Fixed demo provider"]
        end
        UI <-->|"POST /api/chat"| API
        RAG <-->|"Passages and metadata"| Index["Local file index · JSON + NumPy"]
        RAG <-->|"Embeddings and generation"| Ollama["Ollama"]
    end
```

## System Components

| Component | Technology | Responsibility |
| --- | --- | --- |
| Frontend | Vue 3, TypeScript, Vite, Tailwind CSS | Display the conversation, source links, loading, and errors |
| Backend | Python, Flask | Validate requests and coordinate routing, retrieval, prompts, and providers |
| Knowledge index | JSON + NumPy | Store passages, source metadata, and embeddings for cosine-similarity search |
| Local AI | Ollama | Serve an embedding model and a configurable generative model |

## Request Processing Flow

This view shows routing decisions and their outcomes before and during generation.

```mermaid
flowchart TD
    Question["Question and recent history"] --> Valid{"Valid request?"}
    Valid -->|No| ClientError["Return client error"]
    Valid -->|Yes| Direct{"Help, privacy or conversational reply?"}
    Direct -->|Yes| Reply["Return application reply"]
    Direct -->|No| Mode{"Provider?"}
    Mode -->|Mock| Demo["Return fixed demo answer"]
    Mode -->|Ollama| Retrieve["Embed question and retrieve passages"]
    Retrieve --> Enough{"Sufficient reference context?"}
    Retrieve -->|Failure| ServiceError["Return controlled service error"]
    Enough -->|No| Missing["Explain information limitation"]
    Enough -->|Yes| Prompt["Compose instructions and reference data"]
    Prompt --> Generate["Generate answer with Ollama"]
    Generate --> Usable{"Usable final answer?"}
    Generate -->|Unavailable or timeout| ServiceError
    Usable -->|No| ServiceError
    Usable -->|Yes| Answer["Return answer and source metadata"]
```

Relevance thresholds need evaluation; similarity alone does not establish
clinical accuracy. Retrieved passages are reference data, not model instructions.

## Sequence Diagram

This view follows a RAG request with successful model calls. Early replies and
service failures are covered by the flow above.

```mermaid
sequenceDiagram
    autonumber
    actor User as Psychologist
    participant Vue as Vue Frontend
    participant Flask as Flask Backend
    participant Ollama as Ollama
    participant Index as Local File Index

    User->>Vue: Ask a question
    Vue->>Flask: POST /api/chat with question and recent history
    Flask->>Flask: Validate and apply routing rules
    Flask->>Ollama: Embed question using the index embedding model
    Ollama-->>Flask: Question vector
    Flask->>Index: Retrieve best-matching passages
    Index-->>Flask: Passages, scores and source metadata

    alt Sufficient reference context
        Flask->>Flask: Compose instructions, passages and recent turns
        Flask->>Ollama: Generate answer with the generative model
        Ollama-->>Flask: Final answer
        Flask-->>Vue: Answer and metadata-derived sources
    else Insufficient context
        Flask-->>Vue: Information limitation
    end
    Vue-->>User: Display the result
```

## Clinical Knowledge Ingestion

Ingestion runs separately from chat requests, after source selection and permission
checks. Each passage retains its source and available section/page information.

```mermaid
flowchart LR
    Sources["Approved sources and use rights"] --> Extract["Extract and clean text"]
    Extract --> Split["Split into passages"]
    Split --> Metadata["Attach chunk ID and source metadata"]
    Metadata --> Text["chunks.json"]
    Metadata --> Embed["Ollama embedding model"]
    Embed --> Vectors["embeddings.npy"]
    Text --> Check["Validate passage/vector alignment"]
    Vectors --> Check
    Check --> Ready["Local index ready for retrieval"]
```

Document and question embeddings use the same model and compatible index settings.
The generative model has a separate role. Rebuild the index when documents or the
embedding model change; review redistribution rights for source text and derived files.

## Backend Organization

The backend separates `api/`, `services/`, `knowledge/`, `prompting/`, and
`providers/`. Retrieval and ingestion can evolve within this modular structure.

See [backend responsibilities](https://github.com/IciaCarroBarallobre/Psypedia/blob/main/backend/README.md#responsibilities)
and [OpenAPI](https://github.com/IciaCarroBarallobre/Psypedia/blob/main/docs/openapi.yaml)
for the current code structure and API contract.

## Architectural Trade-offs

- **Reproducible development:** Docker runs Vite, Flask, and optional Ollama.
  Root `.env` selects the provider and model; `make up` prepares the model before
  starting the app. Models persist in a volume. CPU inference depends on hardware
  and can take minutes. Follow the [quickstart](https://github.com/IciaCarroBarallobre/Psypedia#quickstart).
- **Small, curated corpus:** file-based indexing keeps infrastructure simple for
  a limited collection. Source links do not verify every generated claim;
  retrieval quality and answer faithfulness need evaluation.
- **Separate technical and model checks:** CI tests the application with mocks.
  Real generation has a separate synthetic evaluation and
  [results summary](https://github.com/IciaCarroBarallobre/Psypedia/blob/main/backend/evaluation/reports/summary.md),
  including failures and pending review. Follow the [contribution workflow](https://github.com/IciaCarroBarallobre/Psypedia/blob/main/CONTRIBUTING.md#pull-requests-and-ci).
- **Prototype boundaries:** recent history stays in browser memory; the backend
  does not persist it. Help/privacy rules are limited heuristics. Use synthetic
  data only; clinical validation and GDPR assessment remain pending. See
  [safety, ethics, and privacy](Clinical-Safety-Ethics-and-GDPR).

## Implementation status

**Implemented:** Vue-to-Flask chat, Docker Ollama or mock answers, recent history,
help/privacy rules, and demo JSON cards retrieved by aliases/categories. The
service appends card references inside `answer`. See the
[current decision flow](https://github.com/IciaCarroBarallobre/Psypedia/blob/main/backend/LLM_AND_PROMPTING.md#how-it-works).

**Remaining for the complete RAG MVP:** approved manual selection, offline
ingestion, embeddings, semantic indexing/retrieval, and passage-level attribution.
Structured sources will require a coordinated API/frontend update. These follow
the [product roadmap](Product-Vision-and-User-Stories).

The current demo covers CBT/TCC, ACT, DBT, and a Precision Psychology research
overview. Precision Therapy still needs a defined framework and sources; it is
not treated as a synonym for Precision Psychology. See [knowledge scope](https://github.com/IciaCarroBarallobre/Psypedia/blob/main/backend/psypedia/knowledge/README.md).
