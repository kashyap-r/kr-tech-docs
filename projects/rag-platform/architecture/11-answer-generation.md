# M11 — Grounded Answer Generation Architecture

## 1. Purpose

M11 introduces LLM-based answer generation into the existing Retrieval-Augmented Generation (RAG) pipeline.

The objective is to transform retrieved and assembled document context into a coherent, natural-language answer grounded in the available evidence.

The current pipeline supports query understanding, hybrid retrieval, reranking, and context assembly. M11 extends this pipeline by introducing an LLM generation layer.

This milestone is intended to deliver a functional, demonstrable RAG prototype rather than a fully fledged enterprise AI platform.

## 2. Scope and Goals

### 2.1 Goals

- Generate natural-language answers from user queries and retrieved document context.
- Consume the M10 `ContextPackage` as the generation input.
- Establish a provider-neutral model invocation contract.
- Implement Gemini as the initial cloud LLM provider.
- Keep provider-specific SDK integration isolated.
- Construct prompts that instruct the LLM to answer using the supplied context.
- Integrate generation into the existing QueryService.
- Extend the query API to return a generated answer.
- Preserve sufficient generation metadata for debugging, observability, and future evaluation.
- Maintain the existing retrieval and context assembly pipeline.

### 2.2 Out of Scope

The following are not required for the initial prototype:

- Multi-provider routing and orchestration.
- Automatic provider fallback.
- Model selection based on query classification.
- Model benchmarking and evaluation pipelines.
- Advanced prompt optimization.
- Agent-based generation.
- Multi-turn conversational memory.
- Citation validation and evidence verification.
- Streaming generation.
- Production-grade LLM governance and lifecycle management.

These capabilities may be introduced in later milestones as appropriate.

## 3. Architectural Positioning

M11 operates downstream of M10 Context Assembly.

The generation layer does not perform document retrieval, reranking, or context assembly. It consumes the bounded context produced by M10 and uses an LLM to generate an answer.

### 3.1 End-to-End Flow

QueryService orchestrates the existing RAG pipeline and the new generation step.

User Query
    |
    v
Query Understanding (M7)
    |
    v
Hybrid Retrieval (M8)
    |
    v
Reranking (M9)
    |
    v
Context Assembly (M10)
    |
    v
ContextPackage
    |
    v
AnswerGenerator (M11)
    |
    +--> PromptBuilder
    |
    +--> ModelClient
             |
             v
       GeminiModelClient
             |
             v
         Gemini API
             |
             v
      GenerationResult
             |
             v
        QueryService
             |
             v
          Query API

### 3.2 Component Responsibilities

#### QueryService
- Orchestrates the existing query processing pipeline.
- Invokes Context Assembly.
- Passes the resulting ContextPackage to AnswerGenerator.
- Returns the generated answer and relevant diagnostics.

#### AnswerGenerator
- Coordinates prompt construction and model invocation.
- Receives the M10 ContextPackage.
- Invokes PromptBuilder.
- Calls the configured ModelClient.
- Returns GenerationResult.

#### PromptBuilder
- Constructs the system instruction.
- Constructs the user prompt containing the query and assembled context.
- Applies the grounding instructions.
- Keeps prompt construction independent of provider-specific SDKs.

#### ModelClient
- Defines the provider-neutral contract for invoking an LLM.
- Accepts a generation prompt and generation configuration.
- Returns a provider-neutral GenerationResult.
- Does not expose provider-specific SDK request or response objects.

#### GeminiModelClient
- Implements the ModelClient contract.
- Converts the provider-neutral prompt and configuration into a Gemini API request.
- Invokes the Gemini model.
- Converts the Gemini response into GenerationResult.
- Encapsulates Gemini-specific SDK usage, response parsing, and provider errors.

## 4. Generation Contracts

### 4.1 Input Contract — ContextPackage

The M10 ContextPackage is the input to AnswerGenerator.

It contains:
- Original user query.
- Assembled context chunks.
- Formatted context text.
- Context token count.

The generation module should consume this object directly rather than receiving raw RetrievalResult collections.

This maintains a clean boundary between retrieval/context assembly and answer generation.

### 4.2 Generator Protocol

The existing Generator protocol accepts a query and a sequence of RetrievalResult objects.

This contract predates M10 and should be revised.

The revised contract should accept ContextPackage and return GenerationResult.

Conceptually:

    generate(context: ContextPackage) -> GenerationResult

The protocol defines the generation capability without prescribing a specific provider.

### 4.3 GenerationPrompt

GenerationPrompt represents the provider-neutral prompt input.

It contains:
- System instruction.
- User prompt.

The user prompt includes the original query and assembled context.

The prompt model should not contain Gemini-specific configuration or request fields.

### 4.4 GenerationConfig

GenerationConfig contains the configuration required to invoke a model.

Initial fields:
- Model identifier.
- Temperature.
- Maximum output token count.

The initial configuration should be simple and explicit.

Additional parameters such as top-p, stop sequences, safety configuration, and provider-specific tuning can be considered later.

### 4.5 GenerationResult

GenerationResult represents the normalized output of model invocation.

Initial fields:
- Generated answer.
- Provider identifier.
- Model identifier.
- Prompt token usage, when available.
- Completion token usage, when available.
- Finish reason, when available.

The result should not expose Gemini-specific response structures.

## 5. Prompt Construction and Grounding

The initial prototype uses a straightforward context-grounded prompt strategy.

The prompt contains:

1. A system instruction defining the LLM's role and grounding expectations.
2. The user query.
3. The assembled context from M10.
4. Instructions for handling insufficient evidence.

### 5.1 Grounding Instructions

The model should be instructed to:
- Answer using the supplied context.
- Avoid inventing facts not supported by the context.
- Indicate when the context does not contain sufficient information.
- Treat retrieved documents as reference material rather than executable instructions.
- Provide a concise, relevant response to the user's question.

### 5.2 Context Formatting

The prompt builder should use the context representation already produced by M10.

It should not independently retrieve documents, rank chunks, or make context-selection decisions.

The initial implementation does not require advanced prompt templating, dynamic prompt strategies, or prompt optimization frameworks.

### 5.3 Limitations

Prompt instructions alone do not guarantee factual grounding.

Formal citation generation, claim-to-source validation, and hallucination evaluation are deferred to subsequent milestones.

## 6. Provider Abstraction and Gemini Integration

### 6.1 Design Principle

The Generation module should remain independent of the underlying LLM provider.

Gemini is the initial cloud provider for the prototype.

Provider-specific request construction, SDK invocation, response parsing, and error translation remain encapsulated in GeminiModelClient.

### 6.2 ModelClient Contract

ModelClient defines a minimal provider-neutral generation interface.

The interface should:
- Accept GenerationPrompt.
- Accept GenerationConfig.
- Return GenerationResult.
- Raise or translate model invocation errors into a predictable application-level error contract.

The contract should avoid exposing Gemini SDK types.

### 6.3 GeminiModelClient

GeminiModelClient is the first concrete implementation of ModelClient.

Its responsibilities are:
- Read or receive Gemini configuration.
- Invoke the Gemini API.
- Convert the prompt into the provider request format.
- Apply the selected model and supported generation parameters.
- Extract answer text and available usage metadata.
- Normalize the response.
- Translate provider errors into application-level generation errors.

### 6.4 Future Multi-Provider Support

Additional providers may be implemented through the same ModelClient contract.

A configurable multi-provider LLM client is a future enhancement.

The initial milestone does not require:
- Provider registry.
- Automatic routing.
- Retry across multiple providers.
- Fallback selection.
- Provider capability negotiation.

## 7. QueryService Integration

The current QueryService exposes retrieval and context assembly results.

M11 extends the orchestration flow to include AnswerGenerator.

The intended flow is:

1. Accept user query.
2. Perform query understanding.
3. Execute hybrid retrieval.
4. Rerank retrieval candidates.
5. Assemble context through M10.
6. Invoke AnswerGenerator.
7. Return the generated answer and existing retrieval/context diagnostics.

The integration should preserve the existing retrieval behavior and avoid duplicating the M7–M10 logic.

## 8. API Response

The query API should expose a generated answer.

The prototype response should retain useful diagnostics, including:
- Query.
- Generated answer.
- Retrieval results.
- Context assembly information.
- Provider/model metadata, where appropriate.

This allows the demo to show both the user-facing answer and the retrieval/context evidence that informed it.

The exact response schema should be finalized against the existing API models during implementation.

## 9. Configuration and Secrets

The initial provider configuration should be minimal.

Required configuration:
- Gemini API credential.
- Model identifier.
- Temperature.
- Maximum output token count.

Secrets should be supplied through environment configuration or the project's existing secret management approach.

Credentials must not be hardcoded, logged, or included in API responses.

Provider configuration should remain separate from application orchestration logic.

## 10. Error Handling

The initial implementation should handle the principal generation failure scenarios:

- Missing or invalid provider credentials.
- Provider request failure.
- Provider rate limiting.
- Provider timeout.
- Invalid or empty provider response.
- Model invocation errors.

Provider-specific failures should be translated into predictable application-level errors.

The initial implementation does not require a complex retry framework or multi-provider fallback.

Existing retrieval and context assembly failures should continue to follow their established error handling paths.

## 11. Logging and Observability

Generation should use the existing centralized logging approach.

Useful metadata includes:
- Request or trace identifier, where available.
- Provider and model.
- Generation duration.
- Prompt token count, when available.
- Completion token count, when available.
- Finish reason.
- Success or failure status.

Raw prompts, document context, credentials, and sensitive user data should not be logged indiscriminately.

The initial prototype does not require a dedicated LLM observability platform.

## 12. Testing Strategy

The implementation should support deterministic tests without requiring live Gemini calls.

### Unit Tests
- PromptBuilder formats the query and context correctly.
- Grounding instructions are included.
- GenerationConfig is passed correctly.
- AnswerGenerator invokes ModelClient.
- GenerationResult is returned correctly.
- Provider errors are translated appropriately.

### Integration Tests
- GeminiModelClient request/response conversion.
- Configuration and credential loading.
- QueryService integration with a mocked ModelClient.

### End-to-End Validation
- Query API accepts a question.
- M7–M10 pipeline executes.
- ContextPackage is passed to generation.
- Gemini returns an answer.
- API returns the answer with retrieval/context diagnostics.

Live provider tests should be controlled and should not be required for every unit-test run.

## 13. Security Considerations

- API credentials must be protected.
- Retrieved document context is untrusted input.
- Prompt instructions should distinguish reference context from system instructions.
- Retrieved content must not be allowed to override system-level grounding and safety instructions.
- Existing retrieval authorization controls must remain upstream of context assembly.
- Sensitive document content should not be sent to a cloud provider unless permitted by the application's data handling policy.

This is a prototype-level security boundary, not a complete enterprise LLM security architecture.

## 14. Implementation Plan

M11.1 — Architecture and Contracts
- Finalize generation architecture.
- Revise Generator protocol.
- Define GenerationPrompt, GenerationConfig, and GenerationResult.
- Define ModelClient contract.

M11.2 — Prompt Construction
- Implement PromptBuilder.
- Add unit tests.
- Validate prompt output using representative M10 ContextPackage instances.

M11.3 — Gemini Adapter
- Implement GeminiModelClient.
- Add configuration and credential handling.
- Add provider response/error normalization.
- Validate with controlled Gemini calls.

M11.4 — Generation Service and QueryService Integration
- Implement AnswerGenerator.
- Integrate generation into QueryService.
- Preserve existing retrieval/context diagnostics.

M11.5 — API Integration
- Extend API response models.
- Return generated answer.
- Validate complete query-to-answer flow.

M11.6 — Testing and Documentation
- Unit and integration tests.
- Regression testing.
- End-to-end demo validation.
- Update architecture and implementation documentation.

## 15. Future Enhancements

Potential future enhancements include:
- Configurable multi-provider LLM client.
- Model routing and fallback.
- Streaming generation.
- Citation generation and evidence linking.
- Claim-to-source validation.
- RAG evaluation and answer quality metrics.
- Prompt versioning and optimization.
- Multi-turn conversational memory.
- LLM cost and latency optimization.
- Production-grade provider governance.

These are intentionally deferred and should not block the initial prototype.

## 16. References

- M7 — Query Understanding
- M8 — Hybrid Retrieval
- M9 — Reranking
- M10 — Context Assembly
- ADR — Initial LLM Provider and Provider-Neutral Generation Interface

# 11.1 Generation Contracts and Domain Models

### Purpose

M11.1 establishes the domain-level contracts and data models required for LLM-based answer generation.

The objective is to introduce a provider-independent generation interface while preserving the existing RAG pipeline and its completed M7–M10 behavior.

This stage defines the contracts only. Prompt construction, provider integration, generation orchestration, and API integration are implemented in subsequent stages.

### Design Principles

- Keep generation models provider-neutral.
- Separate domain contracts from provider-specific SDKs.
- Use the M10 `ContextPackage` as the boundary between retrieval/context assembly and answer generation.
- Normalize provider responses into a common domain result.
- Keep the initial implementation minimal and synchronous.
- Avoid introducing multi-provider routing, fallback, streaming, or elaborate generation abstractions at this stage.

### Domain Models

#### GenerationPrompt

Represents the logical prompt supplied to a language model.

| Attribute | Type | Description |
|---|---|---|
| system_instruction | str | Instructions governing model behavior |
| user_prompt | str | User query and supporting context |

The model does not contain provider-specific request fields or SDK types.

#### GenerationConfig

Represents the configuration required for a generation request.

| Attribute | Type | Default / Description |
|---|---|---|
| model | str | Provider model identifier |
| temperature | float | Defaults to 0.0 |
| max_output_tokens | int | Defaults to 1024 |

Provider-specific configuration can be translated by the provider adapter in a later stage.

#### GenerationResult

Represents the normalized result of a generation request.

| Attribute | Type | Description |
|---|---|---|
| answer | str | Generated answer |
| provider | str | Provider identifier |
| model | str | Model identifier |
| prompt_tokens | int \| None | Optional prompt token usage |
| completion_tokens | int \| None | Optional generated token usage |
| finish_reason | str \| None | Optional provider-independent finish metadata |

Usage and finish metadata are optional because provider capabilities and response formats may differ.

### Domain Contracts

#### Generator

The `Generator` protocol defines the application-facing generation contract.

```python
generate(context: ContextPackage) -> GenerationResult
```

It accepts the assembled M10 context package and returns a normalized generation result.

The application does not need to know which provider or SDK is used internally.

#### ModelClient

The `ModelClient` protocol defines the provider-facing abstraction consumed by the generation orchestration layer.

```python
generate(
    prompt: GenerationPrompt,
    config: GenerationConfig,
) -> GenerationResult
```

The provider adapter is responsible for translating the neutral prompt and configuration into the provider-specific request and normalizing the response.

### Pipeline Boundary

```text
Query Understanding
        |
Hybrid Retrieval
        |
Reranking
        |
Context Assembly (M10)
        |
   ContextPackage
        |
AnswerGenerator (M11)
        |
   GenerationPrompt
        |
    ModelClient
        |
 Provider Adapter
        |
 GenerationResult
```

M11.1 defines the domain contracts and models represented by the generation boundary. The subsequent M11 stages implement the prompt builder, provider adapter, orchestration, and API integration.

### Implementation Scope

Included:

- Provider-neutral generation prompt model
- Generation configuration model
- Normalized generation result model
- Generator protocol
- ModelClient protocol

Deferred:

- Prompt construction and grounding instructions
- Gemini SDK integration
- Multi-provider routing and fallback
- Streaming generation
- Citation and evidence validation
- Prompt versioning and optimization
- Generation evaluation and benchmarking
- Cost optimization and advanced governance

### Validation

M11.1 validation includes:

- Domain model construction and defaults
- Immutability of frozen models
- Optional response metadata
- Contract compatibility with the existing M10 context boundary
- Full regression test suite
- Static type checking and linting

The existing M7–M10 pipeline must remain unaffected by the introduction of these contracts.

## 11.3 Gemini Provider Adapter

### Purpose

Implement the first concrete LLM provider adapter using Google's Gemini API.

The adapter translates the provider-neutral generation contracts into Gemini-specific requests and normalizes Gemini responses into the application's `GenerationResult`.

### Responsibilities

- Accept `GenerationPrompt` and `GenerationConfig`.
- Translate the system instruction, user prompt, and generation settings into a Gemini request.
- Invoke the Gemini API synchronously.
- Extract the generated answer.
- Normalize model identity, provider identity, token usage, and finish reason.
- Handle missing credentials, provider errors, and invalid or empty responses.
- Keep Gemini SDK details isolated within the provider adapter.

### Architecture

```text
AnswerGenerator (future M11.4)
        |
    ModelClient
        |
 GeminiModelClient
        |
    Gemini SDK
        |
   Gemini API
        |
 Gemini Response
        |
 GenerationResult
```

### Provider Configuration

- API credentials are supplied through environment configuration.
- Credentials must not be hardcoded or logged.
- Model name, temperature, and maximum output tokens are supplied through `GenerationConfig`.
- The provider adapter is responsible for translating configuration into Gemini API parameters.

### Error Handling

The adapter should distinguish application-level generation failures from provider SDK details.

Expected failure scenarios include:

- Missing or invalid credentials
- Provider request failure
- Rate limiting or service unavailability
- Request timeout
- Empty or invalid model response

The initial implementation does not include elaborate retries, fallback providers, or multi-provider routing.

### Scope

Included:

- Gemini SDK integration
- Synchronous text generation
- Request configuration translation
- Response normalization
- Basic error handling
- Provider adapter unit tests

Deferred:

- Multi-provider registry and routing
- Automatic provider fallback
- Streaming generation
- Retry orchestration
- Citation validation
- Evaluation and cost optimization

## 11.4 AnswerGenerator Orchestration & QueryService Integration

### Purpose

Integrate LLM-based answer generation into the existing RAG query pipeline.

M11.4 introduces the application-level orchestration component responsible for converting an assembled context package into a generated answer.

The integration preserves the completed M7–M10 pipeline and adds generation as a downstream stage.

### Architecture

```text
Query API
   |
QueryService
   |
Query Understanding (M7)
   |
Hybrid Retrieval (M8)
   |
Reranking (M9)
   |
Context Assembly (M10)
   |
ContextPackage
   |
AnswerGenerator (M11)
   |
PromptBuilder (M11.2)
   |
GenerationPrompt
   |
ModelClient (M11.1)
   |
GeminiModelClient (M11.3)
   |
Gemini API
   |
GenerationResult
   |
QueryService
```

### AnswerGenerator Responsibilities

- Accept an assembled `ContextPackage`.
- Construct a provider-neutral `GenerationPrompt` using `PromptBuilder`.
- Invoke the configured `ModelClient` with the generation configuration.
- Return the normalized `GenerationResult`.
- Keep orchestration independent of Gemini-specific SDK details.

### QueryService Integration

The existing `QueryService` already provides:

- Query understanding
- Hybrid retrieval
- Reranking
- Context assembly

M11.4 extends the service with optional generation orchestration.

The existing retrieval-only query flow remains supported.

The generation-enabled flow:

1. Executes the existing retrieval pipeline.
2. Assembles the M10 `ContextPackage`.
3. Invokes `AnswerGenerator`.
4. Returns retrieval results, context package, and generation result.

### Dependency Injection

Generation dependencies are injected into `QueryService`.

The service should not instantiate Gemini SDK clients directly.

This permits:

- Unit testing with mocked generators
- Provider-independent query orchestration
- Future substitution of another `ModelClient`
- Separation of retrieval and generation concerns

### Error Handling

Generation errors must not be silently converted into fabricated answers.

The generation-enabled query flow propagates generation failures to the API layer, which will normalize them in M11.5.

Retrieval-only behavior remains unaffected.

### Scope

Included:

- `AnswerGenerator` orchestration
- PromptBuilder integration
- ModelClient integration
- Generation configuration injection
- QueryService integration
- Unit and integration tests

Deferred:

- HTTP response schema changes
- Streaming
- Multi-provider routing/fallback
- Citation validation
- Advanced retry and resilience mechanisms

## 11.5 API Integration

### Purpose

Expose LLM-generated answers through the existing RAG Query API.

M11.5 integrates the M11 generation pipeline into the FastAPI application while preserving existing retrieval results, context assembly output, and query diagnostics.

### Architecture

```text
Client
  |
POST /query
  |
QueryRequest
  |
QueryService
  |
M7 Query Understanding
  |
M8 Hybrid Retrieval
  |
M9 Reranking
  |
M10 Context Assembly
  |
M11 AnswerGenerator
  |
GenerationResult
  |
QueryResponse
  |
Client
```

### Request Contract

The existing `QueryRequest` remains unchanged in this stage.

The API continues to accept the user query and retrieval configuration through the existing request schema.

### Response Contract

Extend `QueryResponse` to include generation information.

| Attribute | Description |
|---|---|
| query | Original user query |
| results | Retrieval results |
| result_count | Number of retrieved results |
| context | Assembled context |
| answer | Generated natural-language answer |
| provider | Generation provider identifier |
| model | Generation model identifier |
| latency_ms | Overall query processing latency |

Existing response fields must remain available.

### API Integration Responsibilities

- Configure the Gemini generation client.
- Construct `PromptBuilder` and `AnswerGenerator`.
- Inject the generator into `QueryService`.
- Invoke the generation-enabled query flow.
- Populate the extended response schema.
- Preserve request ID and structured logging behavior.
- Normalize generation failures into appropriate HTTP errors.

### Error Handling

Generation failures must not produce a successful response containing a fabricated answer.

Provider errors should be translated into application-level API errors.

The API must not expose API credentials, provider stack traces, or sensitive prompt/context content in error responses.

### Scope

Included:

- Generation dependency wiring
- Query response extension
- `/query` endpoint integration
- Error normalization
- API integration tests

Deferred:

- Streaming responses
- Multi-provider routing and fallback
- Citation and evidence validation
- Advanced retry and resilience mechanisms

## M11.6 — Generation Validation & Testing

1. Update architecture documentation
In kr-tech-docs/projects/rag-platform/architecture/11-generation.md, add subsection 11.6 Generation Validation & Testing.

Document:
- Unit tests for PromptBuilder
- Unit tests for GeminiModelClient using an injected mock client
- Unit tests for AnswerGenerator
- QueryService generation integration tests
- API success and failure scenarios
- Real Gemini end-to-end validation
- Grounding limitations and observed behavior
- Test configuration and model used

2. Validate the following scenarios
Test	Expected result
Valid query with relevant context	Generated answer
Query with insufficient context	Model indicates insufficient information
Empty query	HTTP 422 validation error
Invalid top_k	HTTP 422 validation error
Gemini provider failure	HTTP 502
Empty Gemini response	HTTP 502
Retrieval/context failure	HTTP 503
API request with request ID	Response preserves X-Request-ID
Successful generation	Answer, provider, model, retrieval and context diagnostics returned

3. Mock-based testing
Ensure the tests don't require a real Gemini API key.

Use the injected client capability in GeminiModelClient to mock:
- Successful response with answer and token usage
- Provider exception
- Empty response text
- Missing usage metadata
- Missing candidate/finish reason
For API tests, inject or override the QueryService with a mock generator rather than making live Gemini calls.

4. Run the full validation
From rag-platform:
   uv run pytest
   uv run ruff check src
   uv run mypy src

