# M12 — Citation Validation Test Strategy

**Status:** Initial test plan; implementation results will be recorded as M12 progresses  
**Related:** [Citation architecture](../architecture/12-citations.md), [ADR-M12.0](../decisions/m12.0-citation-strategy.md)

## 1. Testing objective

Verify that generated citation markers are parsed safely, references are limited to the evidence supplied in the M10 `ContextPackage`, citation metadata comes from trusted context objects, and the QueryService/API integration preserves existing behavior.

These tests establish **structural citation validity**, not semantic entailment. A separate answer-evaluation milestone must assess whether each cited chunk actually supports its claim.

## 2. Test layers

| Layer | What to test | External LLM required? |
|---|---|---|
| PromptBuilder unit tests | Citation instructions, query/context inclusion, exact marker convention, abstention and prompt-injection handling | No |
| Parser unit tests | Valid markers, multiple markers, no markers, malformed syntax, repeated markers, surrounding prose | No |
| Validator unit tests | IDs in ContextPackage accepted; unknown, document-level, malformed or out-of-context IDs rejected | No |
| Resolver unit tests | Trusted chunk/document metadata used; missing file/source metadata remains nullable; no model-authored metadata trusted | No |
| QueryService integration | Valid answer yields citations; invalid answer follows configured policy; retrieval-only methods remain unchanged | No, use mocked ModelClient |
| API tests | Response schema, citation status, citations list, error/failure policy and compatibility with existing fields | No |
| Live smoke test | Real query → retrieval → context → model answer → citation parsing/validation/resolution | Yes, optional credentialed run |

## 3. Required scenarios

| ID | Scenario | Expected behavior |
|---|---|---|
| P01 | Prompt contains query and assembled context | Both included without changing M11 contracts |
| P02 | Prompt explains `[CIT:CHUNK_ID]` format | Exact format documented to model |
| P03 | Prompt says cite only supplied chunk IDs | No instruction to invent IDs or use document IDs |
| P04 | Context sufficient | Model instructed to answer with supporting citations |
| P05 | Context insufficient | Model instructed to abstain/clearly say unavailable |
| C01 | One valid citation | Parsed and accepted |
| C02 | Several valid citations in one answer | All references extracted and validated |
| C03 | Same citation repeated | Deterministic handling; no duplicate citation record unless contract intentionally preserves occurrences |
| C04 | No citation marker | Distinguish missing citations from malformed/unknown citations; apply defined policy |
| C05 | Malformed marker | Fail validation under default conservative policy |
| C06 | Well-formed ID not in ContextPackage | Rejected; must not resolve via vector store or full corpus |
| C07 | Document ID used instead of chunk ID | Rejected unless it exactly matches a valid context chunk ID |
| C08 | Empty context and abstention answer | Safe empty citations result; no fabricated source |
| R01 | Chunk has filename/source location | Citation contains those values from trusted metadata |
| R02 | Metadata absent | Nullable fields; no invented filename or URL |
| R03 | Model output includes fake source title/URL | Ignore; resolve from trusted context only |
| I01 | Invalid marker under fail-closed policy | Answer rejected/flagged according to finalized API behavior |
| I02 | Valid generated answer | Existing query fields plus answer, citation status and structured citations |
| I03 | Retrieval-only QueryService path | Behavior and contract unchanged |
| E01 | Live end-to-end smoke | Inspect answer, markers, resolved source metadata and failure handling |

## 4. Test implementation conventions

- Use small deterministic `ContextPackage` fixtures with known chunk IDs and metadata.
- Mock `ModelClient` for unit and integration tests; standard tests must not require API credentials or call an external model.
- Assert behavior and contracts, not exact LLM wording.
- Include malformed and adversarial model output in parser/validator tests.
- Use parametrized tests for marker syntax and policy behavior where helpful.
- Keep tests in existing module-oriented test layout; likely additions under `tests/generation/` and a dedicated citations test package, aligned with actual repo structure during implementation.
- Run the project's standard validation script, pytest, Ruff and strict mypy; capture command output/log references rather than claiming a run that was not performed.

## 5. Acceptance criteria

- Prompt asks for inline chunk citations and only IDs from the provided context.
- M11 provider-neutral interfaces remain unchanged.
- Parser deterministically extracts markers and handles malformed output.
- Validator rejects unknown/out-of-context references.
- Default policy is conservative and configurable.
- Resolver returns citation details from trusted context metadata only.
- Missing source metadata is represented honestly as unavailable/null.
- No second retrieval or corpus-wide lookup occurs during citation resolution.
- API returns answer and structured citations/status without breaking existing retrieval-only response paths.
- Unit and mocked integration tests pass; live smoke test is documented separately.
- Documentation clearly states that ID validation does not prove semantic entailment.

## 6. Validation record

**Not run yet.** This file is the initial test strategy. Update this section as M12 modules are implemented and validated, including the exact commands, result counts, warnings, and any live provider smoke-test details.
