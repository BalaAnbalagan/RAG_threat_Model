# RAG Architecture Flow Diagram

## Mermaid Flowchart

```mermaid
flowchart LR
    A1[End User / App UX] -->|HTTPS: User Query| P1[Middleware / Orchestrator]

    P1 -->|HTTPS: Search Request / Embedding Query| P2[AI Search Retriever]
    P2 -->|TCP/HTTPS: Vector Search| D1[Vector Store / Embeddings]
    D1 -->|Search Results / Chunks| P2
    P2 -->|Ranked Results| P1

    P1 -->|HTTPS / WebSocket: Prompt + Context| E1[LLM Service]
    E1 -->|HTTPS: Generated Response| P1
    P1 -->|HTTPS: Chat Reply| A1

    %% Ingestion path
    E2[Source Docs (PDFs, FAO, Internal)] -->|Upload / Sync| P3[Document Parser / Indexer]
    P3 -->|Embeddings Write| D1
```

## ASCII Diagram

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                              QUERY FLOW PATH                                 │
└─────────────────────────────────────────────────────────────────────────────┘

    ┌──────────────────┐
    │  End User /      │
    │  App UX          │
    └────────┬─────────┘
             │
             │ HTTPS: User Query
             ▼
    ┌────────────────────┐
    │  Middleware /      │◄─────────────┐
    │  Orchestrator      │              │
    └────┬───────────┬───┘              │
         │           │                  │
         │           │                  │ HTTPS: Generated Response
         │           │                  │
         │           │         ┌────────┴────────┐
         │           │         │  LLM Service    │
         │           │         └─────────────────┘
         │           │                  ▲
         │           │                  │
         │           └──────────────────┘
         │              HTTPS/WebSocket:
         │              Prompt + Context
         │
         │ HTTPS: Search Request / Embedding Query
         ▼
    ┌────────────────────┐
    │  AI Search         │
    │  Retriever         │
    └────────┬───────────┘
             │
             │ TCP/HTTPS: Vector Search
             ▼
    ┌────────────────────┐
    │  Vector Store /    │
    │  Embeddings        │◄───────────────┐
    └────────────────────┘                │
             │                            │
             │ Search Results / Chunks    │
             └────────────────────────────┘


┌─────────────────────────────────────────────────────────────────────────────┐
│                           INGESTION FLOW PATH                                │
└─────────────────────────────────────────────────────────────────────────────┘

    ┌──────────────────────┐
    │  Source Docs         │
    │  (PDFs, FAO,         │
    │   Internal)          │
    └──────────┬───────────┘
               │
               │ Upload / Sync
               ▼
    ┌──────────────────────┐
    │  Document Parser /   │
    │  Indexer             │
    └──────────┬───────────┘
               │
               │ Embeddings Write
               ▼
    ┌──────────────────────┐
    │  Vector Store /      │
    │  Embeddings          │
    └──────────────────────┘
```

## Architecture Components

### Query Flow
1. **End User / App UX** - User interface layer where queries originate
2. **Middleware / Orchestrator** - Central coordination layer managing request flow
3. **AI Search Retriever** - Component responsible for semantic search and ranking
4. **Vector Store / Embeddings** - Database storing document embeddings for similarity search
5. **LLM Service** - Large Language Model that generates responses based on context

### Ingestion Flow
1. **Source Docs** - Original documents (PDFs, FAO documents, internal files)
2. **Document Parser / Indexer** - Processes and chunks documents, generates embeddings
3. **Vector Store / Embeddings** - Stores the processed embeddings for retrieval

### Communication Protocols
- **HTTPS** - Secure HTTP for most API communications
- **WebSocket** - Real-time bidirectional communication with LLM
- **TCP/HTTPS** - Vector database queries

