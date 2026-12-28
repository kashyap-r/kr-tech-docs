# RAG Platform --- Validation Runbook

## Purpose

Repeatable local procedure for validating code changes and milestones
through automated regression, static analysis, API smoke tests, optional
live LLM checks, and evidence capture.

## Prerequisites

-   Run from repository root.
-   Python environment and dependencies managed by `uv`.
-   Required local configuration present.
-   Valid provider credentials only for live provider tests.
-   Changes saved and repository revision identified.

``` bash
uv sync
git rev-parse HEAD
git status --short
```

Never print, paste, or commit API keys. Keep `.env` and secret-bearing
files out of Git.

## Automated Regression

Run the consolidated script:

``` bash
./scripts/run_validation.sh
```

If execute permission is missing:

``` bash
chmod +x scripts/run_validation.sh
./scripts/run_validation.sh
```

Or invoke through Bash:

``` bash
bash scripts/run_validation.sh
```

Review the timestamped output under `logs/test-results/<timestamp>/`.
Expected artifacts depend on the current script and may include
`pytest.log`, `pytest-results.xml`, `ruff.log`, `mypy.log`, and
`validation_summary.txt`. Verify actual filenames after each run.

## Individual Checks

``` bash
uv run pytest -v
uv run pytest -v --junitxml=pytest-results.xml
uv run ruff check src tests
uv run mypy src
```

## API Smoke Tests

Start the API using the project's configured entry point. For example,
if `rag_platform.api` is the current module:

``` bash
uv run uvicorn rag_platform.api:app --reload
```

Health:

``` bash
curl -i http://127.0.0.1:8000/health
```

Expected: HTTP 200 and the response defined by the API contract.

Corpus query:

``` bash
curl -i -X POST http://127.0.0.1:8000/query \
  -H "Content-Type: application/json" \
  -d '{"query":"What is the company'\''s work-from-home policy?"}'
```

Review HTTP status, query understanding, retrieval/reranking, context
assembly, grounded answer, provider/model metadata, token metadata if
available, and error handling. Follow the actual API response contract;
do not assume fields that are not implemented.

## Optional Live OpenAI Validation

Use a corpus-answerable query such as "What is the company's
work-from-home policy?" Confirm the request completes, retrieved context
is relevant, answer is grounded, provider/model metadata is correct
where exposed, and logs do not expose secrets.

Use an unsupported question such as "What is the company's current stock
price and ticker?" Confirm the assistant does not invent absent facts
and follows configured unknown-answer behavior.

Live results may vary; do not assert exact wording in tests.

## Failure Investigation

1.  Identify failed check and exit code in the summary.
2.  Open the detailed log.
3.  Reproduce using the individual command.
4.  Classify as code, test, environment/configuration, dependency, or
    external-provider issue.
5.  Fix or document the issue.
6.  Rerun the failed check and full regression.
7.  Record final result and limitations.

Do not mark failed or skipped checks as passed.

## Evidence

Record milestone, date/time, Git SHA, pytest counts/outcome, Ruff, Mypy,
API and live-provider outcomes, limitations, and log path. Keep
generated logs out of source control unless a specific report is
intentionally selected.

## Related

-   `testing-strategy.md`
-   `test-coverage.md`
-   `validation-reports/README.md`
