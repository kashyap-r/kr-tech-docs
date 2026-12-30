# M12 — Citations & Validation Runbook

**Project:** RAG Platform  
**Module:** M12 — Citations  
**Purpose:** Independent execution, testing, debugging, and regression validation  
**Environment:** Python with `uv`

---

## 1. Purpose

This runbook documents how to independently execute and validate the M12 Citations module at any time.

It is intended to support:

- Independent M12 testing without manually executing the entire RAG pipeline.
- Debugging citation parsing, validation, and source resolution.
- Testing M12 integration with QueryService and FastAPI.
- Regression testing after code changes.
- Verifying citation grounding and source attribution.

## 2. M12 Citation Processing Flow

M12 validates that generated answers reference chunks present in the assembled context and resolves validated citation IDs into source metadata.

```mermaid
flowchart TD
    A[Generated Answer] --> B[Citation Parser]
    B --> C[Extract Citation IDs]
    C --> D[Citation Validator]
    E[Context Package] --> D
    D --> F{Validation Result}
    F -->|Invalid| G[CitationGroundingError]
    F -->|Valid| H[Citation Resolver]
    I[Chunk Metadata] --> H
    H --> J[Resolved Citation Sources]
    J --> K[QueryService Result]
    K --> L[FastAPI QueryResponse]
```

## 3. Citation Marker Format

Generated answers use the following citation marker:

`[CIT:CHUNK_ID]`

Example:

```text
Employees may work remotely according to the company's remote
work policy. [CIT:chunk-123]
```

The citation ID must correspond to a chunk in the exact `ContextPackage` used for generation.

## 4. Independent M12 Test Execution

Run the commands from the `rag-platform/` project root.

### 4.1 Run citation module tests

```bash
uv run pytest tests/citations/ -v
```

This validates citation-specific functionality, including parsing, validation, and resolution.

### 4.2 Run QueryService citation integration tests

```bash
uv run pytest tests/query/test_service.py -v
```

This validates the citation integration with QueryService, including valid citations, unknown citation IDs, malformed markers, and answers without citations.

### 4.3 Run FastAPI citation integration tests

```bash
uv run pytest tests/api/test_api.py -v
```

This validates API behavior, citation serialization, and HTTP error handling for citation grounding failures.

### 4.4 Run complete regression suite

```bash
uv run pytest
```

**Latest project validation baseline:**

- 139 passed
- 2 warnings
- 24.10 seconds

This is the current reported regression baseline, not a guaranteed result for future code changes.

## 5. Static Type Checking

Run mypy against the RAG platform source:

```bash
uv run mypy src/rag_platform
```

Latest reported result:

```text
Success: no issues found in 56 source files
```

## 6. Manual API Validation

### 6.1 Start the FastAPI server

Open a terminal from the `rag-platform/` project root:

```bash
uv run uvicorn rag_platform.api:app --reload
```

Keep this terminal running.

If the application uses a different configured ASGI import path, use the project's actual module path.

### 6.2 Verify the health endpoint

Open a second terminal and run:

```bash
curl http://127.0.0.1:8000/health
```

The server must be running before executing this command.

If you receive:

```text
curl: (7) Failed to connect to 127.0.0.1 port 8000
```

check that:
- Uvicorn is running.
- Startup completed without an exception.
- The application is listening on port 8000.
- The configured host and port match the curl command.

### 6.3 Execute a query

```bash
curl -X POST http://127.0.0.1:8000/query \
  -H "Content-Type: application/json" \
  -d '{"query":"What is the remote work policy?","top_k":3}'
```

Expected response includes the generated answer, retrieved context, and resolved citations, according to the current API response contract.

Example response structure:

```json
{
  "answer": "Employees may work remotely according to company policy. [CIT:chunk-123]",
  "citations": [
    {
      "chunk_id": "chunk-123",
      "document_id": "doc-001",
      "source_name": "Employee Handbook",
      "source_uri": "https://example.com/employee-handbook",
      "page": 12,
      "section": "Remote Work"
    }
  ]
}
```

The values above are illustrative; actual response content depends on the indexed documents and generated answer.

## 7. Citation Validation Scenarios

| Scenario | Expected behavior |
|---|---|
| Valid citation ID | Citation resolves to source metadata |
| Unknown citation ID | Validation fails |
| Malformed citation marker | Validation fails |
| Answer contains no citation markers | Validation fails under current strict policy |
| Valid citation with source metadata | Source information returned in response |
| Unsafe or local source URI | URI is not exposed as a public source link |
| Invalid citation grounding | Query API returns HTTP 502 |

## 8. Debugging Guide

### Parser issues

Check:

`src/rag_platform/citations/parser.py`

Verify:
- Citation marker format.
- Extraction of citation IDs.
- Handling of malformed markers.

### Validator issues

Check:

`src/rag_platform/citations/validator.py`

Verify:
- Cited IDs are checked against the exact ContextPackage.
- Unknown chunk IDs are reported.
- Malformed markers are rejected.
- Missing citation markers follow the current strict policy.

### Resolver issues

Check:

`src/rag_platform/citations/resolver.py`

Verify:
- Citation IDs map to the correct chunk metadata.
- Document and source fields are resolved correctly.
- Page values are converted to positive integers where valid.
- Only safe absolute HTTP(S) source URIs are exposed.
- Local file paths and unsafe URI schemes are excluded.

### QueryService integration issues

Check:

`src/rag_platform/query/service.py`

Verify:
- Generation result is parsed.
- Citation validation occurs against the exact assembled ContextPackage.
- Invalid grounding raises CitationGroundingError.
- Valid citations are resolved.
- The result returns retrieval results, context package, generation result, and citation sources.

### API integration issues

Check:

`src/rag_platform/api.py`

Verify:
- QueryService returns the expected four values.
- Citation sources are serialized into the response model.
- CitationGroundingError maps to HTTP 502.
- Completion logs include citation count.

## 9. Recommended Validation Sequence

After making changes to M12:

```bash
uv run pytest tests/citations/ -v
uv run pytest tests/query/test_service.py -v
uv run pytest tests/api/test_api.py -v
uv run mypy src/rag_platform
uv run pytest
```

For live API validation:

1. Start Uvicorn.
2. Call `/health`.
3. Execute `/query`.
4. Inspect answer citation markers.
5. Verify returned source metadata.
6. Review structured logs for citation validation and resolution.

## 10. Current Implementation Policy

The current implementation enforces strict citation grounding.

An answer that contains no citation markers is rejected by the citation validator. Unknown or malformed citations also result in grounding failure.

This behavior is intentional under the current policy. Any future exception for empty-context answers or other non-cited responses should be handled as an explicit design decision with corresponding tests.

---

**M12 Status:** Citation parsing, validation, resolution, QueryService integration, and API integration implemented and covered by tests.

**Latest reported full regression:** 139 passed, 2 warnings.

**Latest reported static analysis:** Mypy successful across 56 source files.
