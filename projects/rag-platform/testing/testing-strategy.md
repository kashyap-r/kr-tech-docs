# RAG Platform --- Testing Strategy

## Purpose

Define a lightweight, repeatable testing approach for the RAG Platform
prototype/demo. Prioritize component correctness, integration contracts,
regression stability, and answer grounding without premature test
infrastructure.

## Principles

-   Test observable behavior and domain contracts.
-   Keep automated tests fast, deterministic, and safe to run without
    API credentials.
-   Mock external provider SDKs and paid/network-dependent boundaries in
    automated tests.
-   Use representative fictional HR corpus fixtures.
-   Test success, empty-result, malformed-input, configuration, and
    provider-error paths.
-   Validate answer grounding and conservative behavior for unsupported
    questions.
-   Record repeatable validation evidence.
-   Defer production-scale test infrastructure until justified.

## Test Levels

  -------------------------------------------------------------------------
  Level             Purpose           Examples            External calls
  ----------------- ----------------- ------------------- -----------------
  Unit              Individual        Chunking, prompt    Mocked
                    logic/contracts   builder, provider   
                                      response mapping    

  Component         Subsystem         Retrieval,          Local/mocked
                    behavior          reranking, context  
                                      assembly            

  Integration       Connected modules QueryService        Provider mocked
                                      pipeline            

  API               HTTP contract     `/health`,          Local app
                                      `/query`,           
                                      validation/errors   

  End-to-end        Full real         Query → retrieval → Optional live LLM
                    pipeline          context →           
                                      generation          

  Static analysis   Style/type        Ruff, Mypy          None
                    defects                               
  -------------------------------------------------------------------------

## Automated vs Live Validation

Automated regression includes full pytest, Ruff, and Mypy. It should not
require live provider credentials or incur model charges.

Live LLM validation is a separate smoke test: it verifies
credential/model access, real adapter integration, pipeline completion,
grounding, and metadata. Live outputs are variable; assess semantic
correctness, not exact wording.

## Quality Gates

A required automated run is green when pytest, Ruff, and Mypy pass. For
API/provider milestones, run relevant API smoke tests and live provider
validation when required. Do not mark skipped or failed checks as
passed.

## Test Data

Use deterministic unit inputs, representative parsed documents/metadata,
fictional HR policy corpus examples, mocked SDK responses, and explicit
error/empty cases. Do not place real personal or confidential data in
fixtures or logs.

## Coverage and Deferred Work

See `test-coverage.md`. Possible future additions include coverage
thresholds, large-scale performance/load tests, automated answer-quality
evaluation, CI quality gates, provider contract/resilience tests, and
authorization/security testing. These are deferred until adopted as
milestone requirements.
