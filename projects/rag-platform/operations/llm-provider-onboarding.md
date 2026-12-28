# LLM Provider Onboarding and Operations Runbook

## 1. Purpose

This document describes the process for adding, configuring, validating, deploying, and maintaining Large Language Model (LLM) providers in the RAG Platform.

The objective is to make provider onboarding a controlled and repeatable engineering and operational activity without introducing provider-specific dependencies into the core RAG pipeline.

This document also serves as an operational reference for:
- Adding new LLM providers.
- Switching between existing providers and models.
- Configuring API credentials and endpoints.
- Validating provider connectivity and generation behavior.
- Troubleshooting provider failures.
- Managing provider upgrades and decommissioning.

## 2. Architectural Context

The RAG platform uses a provider-independent generation architecture.

The generation flow is:

`ContextPackage → AnswerGenerator → PromptBuilder → ModelClient → LLM Provider`

The provider adapter implements the existing `ModelClient` contract.

### Core components

| Component | Responsibility |
|---|---|
| `ContextPackage` | Contains the assembled retrieval context |
| `PromptBuilder` | Constructs the generation prompt using retrieved context |
| `GenerationPrompt` | Provider-neutral representation of the prompt |
| `GenerationConfig` | Model and generation parameters |
| `ModelClient` | Provider-independent generation interface |
| Provider Adapter | Communicates with the selected LLM provider |
| `GenerationResult` | Provider-neutral response and generation metadata |
| `AnswerGenerator` | Orchestrates prompt construction and model invocation |
| `QueryService` | Integrates retrieval, context assembly, and generation |
| API | Exposes generation through the existing query endpoint |

### Architectural principle

Adding a provider must not require changes to the RAG retrieval, reranking, context assembly, or API response contracts.

Provider-specific concerns must remain isolated within the adapter and provider configuration.

## 3. Supported and Planned Providers

| Provider | Adapter | Status |
|---|---|---|
| Google Gemini | GeminiClient | Existing implementation |
| OpenAI | OpenAIClient | Planned / onboarding |
| OpenRouter | OpenRouterClient | Planned / onboarding |
| Additional providers | Provider-specific adapter | Future extension |

Provider status should be updated as implementations are completed and validated.

## 4. Provider Onboarding Workflow

Adding a new provider follows these stages:

1. Review provider API and supported model capabilities.
2. Confirm compatibility with the `ModelClient` contract.
3. Implement the provider adapter.
4. Add provider-specific configuration.
5. Integrate provider selection into initialization or factory logic.
6. Implement unit tests using mocked provider responses.
7. Run the full existing test suite.
8. Validate live provider connectivity.
9. Validate generation using real RAG retrieval context.
10. Validate grounding, insufficiency handling, and response behavior.
11. Review logging, error handling, latency, and token usage.
12. Document operational configuration and limitations.
13. Deploy and monitor.
14. Update this runbook and provider support status.

## 5. Adapter Implementation Requirements

Each provider adapter must:

- Implement the existing `ModelClient` interface.
- Accept a `GenerationPrompt` and `GenerationConfig`.
- Return a `GenerationResult`.
- Translate provider-specific request and response formats.
- Handle provider-specific authentication.
- Apply appropriate timeouts.
- Handle API errors and rate limits.
- Normalize token usage and finish-reason metadata where available.
- Avoid exposing provider SDK types to the core generation layer.
- Avoid logging API keys, credentials, or sensitive prompt content.
- Convert provider failures into controlled application-level generation errors.

Provider-specific exceptions must be logged with sufficient diagnostic information while exposing safe, normalized errors to API consumers.

## 6. Configuration and Provider Selection

Provider configuration should be externalized from application code.

Example OpenAI configuration:

```dotenv
LLM_PROVIDER=openai
LLM_MODEL=gpt-5.4-mini
OPENAI_API_KEY=<secret>
OPENAI_BASE_URL=https://api.openai.com/v1
```

Example OpenRouter configuration:

```dotenv
LLM_PROVIDER=openrouter
LLM_MODEL=openai/gpt-oss-120b
OPENROUTER_API_KEY=<secret>
OPENROUTER_BASE_URL=https://openrouter.ai/api/v1
```

Example Gemini configuration:

```dotenv
LLM_PROVIDER=gemini
LLM_MODEL=<configured-gemini-model>
GEMINI_API_KEY=<secret>
```

**Important:** Model identifiers, endpoint compatibility, and availability must be verified against the selected provider and account before deployment.

Provider selection should occur during application initialization through a centralized configuration or factory mechanism.

Switching the configured provider should not require modifying the core RAG pipeline.

## 7. Credential Management

For local development:

- Store credentials in a local `.env` file.
- Ensure `.env` is excluded from Git.
- Provide a `.env.example` containing configuration keys but no secrets.

For production:

- Use a managed secrets solution.
- Inject credentials through the deployment environment or secret manager.
- Restrict access according to least-privilege principles.
- Rotate credentials periodically and when compromise is suspected.
- Never log credentials or include them in API responses.

## 8. Testing and Validation

### 8.1 Unit tests

Validate:

- Correct request construction.
- Model and generation configuration handling.
- Successful response normalization.
- Token usage extraction when available.
- Handling of missing optional metadata.
- Empty or invalid provider responses.
- Authentication failures.
- Rate limits and provider errors.
- Timeout behavior.
- Exception translation.

Tests must use mocked provider responses and must not require live credentials.

### 8.2 Regression tests

After adding a provider, execute the full existing test suite.

Validate that:

- Existing provider behavior remains unchanged.
- `PromptBuilder` remains provider-independent.
- `AnswerGenerator` remains provider-independent.
- `QueryService` behavior remains unchanged.
- Existing API request and response contracts remain unchanged.
- Retrieval, reranking, and context assembly continue to pass regression tests.

### 8.3 Live provider validation

Validate:

- Provider authentication.
- Model availability.
- Successful text generation.
- Correct model identification in response metadata.
- Handling of insufficient context.
- Grounding of answers in retrieved documents.
- Latency and token usage.
- Failure handling and request correlation.

Live provider tests should be separately marked so they can be run intentionally without making the normal unit-test suite dependent on external services.

## 9. Operational Deployment Checklist

Before enabling a new provider in an environment:

- [ ] Provider adapter implemented.
- [ ] Configuration validated.
- [ ] Credentials securely provisioned.
- [ ] Unit tests passed.
- [ ] Full regression suite passed.
- [ ] Static analysis and linting passed.
- [ ] Live provider connectivity verified.
- [ ] Live RAG generation verified.
- [ ] Grounding and insufficiency behavior verified.
- [ ] Error handling and timeouts validated.
- [ ] Logs reviewed for sensitive information.
- [ ] Latency and token usage reviewed.
- [ ] Provider/model selection documented.
- [ ] Rollback configuration available.

## 10. Monitoring and Observability

Generation operations should emit structured telemetry where applicable.

Recommended fields:

- Request ID.
- Provider name.
- Model identifier.
- Generation success or failure.
- Latency.
- Token usage.
- Finish reason.
- Error category.
- Retry count, if retries are implemented.

Avoid logging full prompts, retrieved document contents, API credentials, or other sensitive information by default.

Operational monitoring should track:

- Provider availability.
- Generation error rate.
- Rate-limit failures.
- Latency distribution.
- Token consumption and estimated cost.
- Timeout frequency.
- Empty or incomplete responses.

## 11. Troubleshooting

| Symptom | Potential cause | Investigation |
|---|---|---|
| Authentication failure | Missing, invalid, or expired key | Verify secret configuration and provider account |
| Model not found | Incorrect model identifier or access restrictions | Verify model availability and account access |
| Request timeout | Provider latency or network issue | Review timeout configuration and latency telemetry |
| HTTP 429 | Provider rate limit or quota | Check quota, concurrency, and rate limits |
| HTTP 5xx | Provider-side failure | Inspect original exception and provider status |
| Empty response | Unexpected provider response or finish condition | Review response normalization and finish metadata |
| API returns 502 | Generation/provider failure | Inspect chained exception and generation logs |
| API returns 503 | Application-level failure | Review service initialization and application logs |
| Tests fail without credentials | Live client instantiated during test collection or initialization | Review initialization lifecycle and mock injection |

Always inspect the original provider exception during troubleshooting. A generic wrapped `GenerationError` may hide the underlying HTTP status, authentication problem, model error, or SDK exception.

## 12. Provider Switching and Rollback

Provider switching should be configuration-driven wherever possible.

Rollback procedure:

1. Identify the last known-good provider and model configuration.
2. Restore the previous provider selection.
3. Restore or verify its credentials.
4. Restart or reload the application according to deployment procedures.
5. Validate `/health`.
6. Execute a representative `/query` request.
7. Confirm generation and retrieval behavior.
8. Review error rate and latency.
9. Record the incident or change outcome.

Provider switching must not require changes to the retrieval pipeline or API contract.

## 13. Future Enhancements

Potential operational capabilities include:

- Provider health checks.
- Provider-specific rate limiting.
- Retry and backoff policies.
- Circuit breakers.
- Fallback provider selection.
- Model routing by query complexity.
- Cost-aware model selection.
- Provider performance benchmarking.
- Generation quality evaluation.
- Streaming generation.
- Provider-specific deployment configuration.

These capabilities should be introduced as separate, explicitly validated enhancements rather than implicitly coupled to provider onboarding.

## 14. Change History

| Version | Change |
|---|---|
| 0.1 | Initial provider onboarding and operations runbook |
