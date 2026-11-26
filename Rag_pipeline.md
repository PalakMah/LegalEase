# LegalEase - RAG Pipeline

Document-grounded question answering for LegalEase. Uploaded contracts are parsed, split into clause-aware chunks, indexed for hybrid (keyword + semantic) search, and retrieved at question time so the LLM answers from the document itself, with citations.

> **Status note:** This document describes the target design for the RAG layer. The "Status" column in each section marks what is implemented. Update it to match the code before relying on any claim here.

## Table of contents

1. [Goals](#goals)
2. [Architecture](#architecture)
3. [Pipeline stages](#pipeline-stages)
4. [API integration](#api-integration)
5. [Data model](#data-model)
6. [Configuration](#configuration)
7. [Module layout](#module-layout)
8. [Deployment modes](#deployment-modes)
9. [Security and privacy](#security-and-privacy)
10. [Evaluation](#evaluation)
11. [Testing](#testing)
12. [Limitations](#limitations)
13. [Roadmap](#roadmap)

## Goals

- Answer questions using the user's own document, not the model's memory.
- Show exactly which clause an answer came from (section and page).
- Handle both exact-term queries ("Section 12.3", "indemnify") and paraphrased ones ("can they end this early?").
- Respect the selected jurisdiction on every answer.
- Keep uploads responsive by indexing inside the existing background job.

## Architecture

```mermaid
flowchart TD
    subgraph Indexing["1. Indexing (upload job)"]
        A[Upload PDF / DOCX / TXT] --> B[Parse text + layout]
        B --> C[Clause-aware chunking]
        C --> D[Embed + build BM25]
        D --> E[(Per-user index)]
    end

    subgraph Retrieval["2. Retrieval (per question)"]
        Q[Question + history] --> R[Rewrite to standalone query]
        R --> S1[BM25 top-N]
        R --> S2[Dense top-N]
        E --> S1
        E --> S2
        S1 --> F[Reciprocal rank fusion]
        S2 --> F
        F --> G[Cross-encoder rerank]
    end

    subgraph Generation["3. Generation"]
        G --> H[Build prompt: jurisdiction + chunks]
        H --> I[LLM via ai_service]
        I --> J[Validate citations]
        J --> K[Answer + sources]
    end
```

Short documents can skip retrieval entirely: if the full text fits within `RAG_DIRECT_CONTEXT_TOKENS`, it is sent to the LLM directly.

## Pipeline stages

### 1. Parse

| Item | Detail | Status |
|---|---|---|
| PDF text | PyMuPDF block-level extraction, keeps page numbers | Planned |
| DOCX text | python-docx, keeps heading styles | Planned |
| Scanned PDFs | Detect pages with no text layer, then OCR or flag | Planned |
| Cleanup | Remove repeated headers/footers, normalize whitespace and hyphenation | Planned |

### 2. Chunk

Chunking follows document structure, because a clause split in half can change its meaning.

- Split on headings and numbered clauses (`Article`, `Section`, `1.2.3`).
- Within a section, cap chunks at `RAG_CHUNK_TOKENS` with `RAG_CHUNK_OVERLAP` overlap.
- Keep definition sections as their own chunks.
- Attach metadata to every chunk: `doc_id`, `user_id`, `section`, `page`, `char_start`, `char_end`.

### 3. Index

- **Dense:** sentence embeddings of each chunk (`EMBEDDING_MODEL`).
- **Sparse:** BM25 over the same chunks.
- **Storage:** `pgvector` in the existing Postgres for embeddings and metadata. BM25 is built in memory from decrypted text (see [Security](#security-and-privacy)).

### 4. Retrieve

1. **Rewrite** the question using the last few turns, so follow-ups like "what about that clause?" become standalone queries.
2. **Search** with BM25 and dense retrieval, each returning `RAG_CANDIDATES_PER_RETRIEVER` results, always filtered by `user_id` and `doc_id`.
3. **Fuse** the two ranked lists with reciprocal rank fusion:

   ```python
   def rrf(rankings, k=60):
       scores = {}
       for ranking in rankings:
           for rank, chunk_id in enumerate(ranking, start=1):
               scores[chunk_id] = scores.get(chunk_id, 0) + 1 / (k + rank)
       return sorted(scores, key=scores.get, reverse=True)
   ```

4. **Rerank** the fused candidates with a cross-encoder and keep the top `RAG_TOP_K`.

### 5. Generate

- The system prompt carries the jurisdiction instruction (see the main README).
- Each retrieved chunk is labeled, for example `[S1 | Section 4.2 | p.3]`.
- The model is told to answer only from the supplied context, cite labels, and reply "not covered in this document" when the context is insufficient.
- Low temperature; streaming where the client supports it.

### 6. Validate and respond

- Every cited label must exist in the retrieved set. Unsupported claims are removed or the answer is regenerated once.
- The response includes structured sources so the UI can highlight the clause.

### 7. Corrective fallback (optional)

If the best rerank score is below `RAG_MIN_RERANK_SCORE`, or the question concerns enforceability under a jurisdiction, an external step (legal corpus or web search) supplies additional context. External sources are always labeled separately from the document's own clauses.

## API integration

**Upload** (`POST /upload`): the background job gains an `indexing` step after text extraction, so the existing status endpoint reports it alongside extraction and analysis.

**Chat** (`POST /chat`):

```json
{
  "message": "Can the landlord terminate without notice?",
  "jurisdiction": "California Law",
  "document_id": "3f2a..."
}
```

Response:

```json
{
  "response": "Under Section 8.1, the landlord may terminate only with 30 days' written notice...",
  "sources": [
    { "id": "S1", "section": "8.1", "page": 6, "snippet": "..." }
  ]
}
```

The `document_id` and `sources` fields are additions to the current request/response shape.

## Data model

```sql
CREATE EXTENSION IF NOT EXISTS vector;

CREATE TABLE document_chunks (
  id            BIGSERIAL PRIMARY KEY,
  doc_id        UUID    NOT NULL,
  user_id       UUID    NOT NULL,
  section       TEXT,
  page          INT,
  char_start    INT,
  char_end      INT,
  text_encrypted BYTEA  NOT NULL,
  embedding     VECTOR(384) NOT NULL   -- dimension depends on EMBEDDING_MODEL
);

CREATE INDEX ON document_chunks (user_id, doc_id);
CREATE INDEX ON document_chunks USING hnsw (embedding vector_cosine_ops);
```

Deleting a document must delete its chunks.

## Configuration

All values are proposed defaults; tune them on your evaluation set.

| Variable | Default | Purpose |
|---|---|---|
| `RAG_ENABLED` | `true` | Turn the retrieval path on or off |
| `RAG_DIRECT_CONTEXT_TOKENS` | model dependent | Below this size, skip retrieval and send the full text |
| `RAG_CHUNK_TOKENS` | `400` | Target chunk size |
| `RAG_CHUNK_OVERLAP` | `50` | Overlap between chunks |
| `RAG_CANDIDATES_PER_RETRIEVER` | `20` | Results from each of BM25 and dense search |
| `RAG_RRF_K` | `60` | Fusion constant |
| `RAG_TOP_K` | `5` | Chunks passed to the LLM after reranking |
| `RAG_MIN_RERANK_SCORE` | tuned | Threshold that triggers the corrective fallback |
| `EMBEDDING_MODEL` | tuned | Embedding model name |
| `RERANKER_MODEL` | tuned | Cross-encoder model name |

Existing variables (`BYTEZ_API_KEY`, `DATABASE_URL`, `REDIS_URL`, `DOCUMENT_ENCRYPTION_KEY`, and so on) are unchanged.

## Module layout

```
backend/services/rag/
├── parser.py       # extraction, OCR fallback, cleanup
├── chunker.py      # clause-aware splitting and metadata
├── indexer.py      # embeddings, BM25 build, storage
├── retriever.py    # hybrid search, fusion, rerank
├── prompt.py       # jurisdiction and context prompt
└── pipeline.py     # index_document() and answer()
```

- `routers/legal_routes.py` calls `pipeline.index_document()` from the upload job and `pipeline.answer()` from `/chat`.
- `services/ai_service.py` remains the only module that talks to the LLM.

## Deployment modes

| Mode | Where | Behavior |
|---|---|---|
| Full backend | Persistent host (Docker, VM, Render, etc.) | Full hybrid pipeline with local embedding and rerank models |
| Serverless (Vercel) | Vercel functions | No heavy ML packages. Uses the direct-to-LLM path, or hosted embedding and vector APIs |

When using the serverless build, set `VITE_API_URL` to a full backend host if retrieval features are required.

## Security and privacy

- Every query is filtered by `user_id` and `doc_id`; there is no cross-user retrieval.
- Raw chunk text is encrypted at rest with `DOCUMENT_ENCRYPTION_KEY`. Because encrypted text cannot be keyword-searched, BM25 is built in memory from decrypted text, and embeddings and metadata are stored separately.
- Retrieved chunks are sent to the third-party LLM provider. Disclose this to users and review the provider's data-handling terms.
- Chunks are deleted when the document is deleted.
- Answers are explanatory aids, not legal advice.

## Evaluation

Quality is measured on a hand-labeled set of questions per sample contract, each with its known relevant clause(s).

| Metric | What it measures |
|---|---|
| recall@k | Whether the relevant clause appears in the top k retrieved chunks |
| MRR | How high the first relevant chunk ranks |
| Faithfulness | Whether every claim in the answer is supported by the retrieved context |
| Citation validity | Whether every cited source exists in the retrieved set |

Results (fill in after running the evaluation):

| Configuration | recall@5 | MRR | Faithfulness |
|---|---|---|---|
| Dense only | TBD | TBD | TBD |
| BM25 only | TBD | TBD | TBD |
| Hybrid + RRF | TBD | TBD | TBD |
| Hybrid + RRF + rerank | TBD | TBD | TBD |

## Testing

- Unit tests for the chunker (clause boundaries, overlap, metadata), fusion, and citation validation.
- Retrieval tests against the labeled evaluation set.
- Pipeline tests with the LLM mocked, following the pattern in `tests/test_ai_pipeline.py`.
- Run the evaluation in CI so chunking or model changes cannot silently reduce quality.

```bash
cd backend
pytest tests/test_rag_chunker.py tests/test_rag_retrieval.py
```

## Limitations

- The LLM can still misread or overstate a clause; citations let users verify.
- Scanned documents depend on OCR quality.
- Jurisdiction analysis relies on the model's training knowledge unless a legal corpus is added.
- Very long documents may need larger `RAG_TOP_K` or multi-step summarization.

## Roadmap

- [ ] Clause-aware chunking with section metadata
- [ ] Hybrid retrieval with rank fusion
- [ ] Citations in `/chat` responses and UI highlighting
- [ ] Query rewriting for follow-up questions
- [ ] Cross-encoder reranking
- [ ] Labeled evaluation set and CI regression check
- [ ] Jurisdiction-specific legal corpus for the corrective fallback
- [ ] Streaming responses
- [ ] Caching by document hash
