# Validation Reports and Execution Evidence

## Purpose

Describe how milestone validation evidence is recorded. Detailed logs
are generated locally under `logs/test-results/<timestamp>/`; do not
commit every generated log by default. Keep a concise, durable milestone
summary when useful.

## Naming

-   `M11-generation-validation-YYYYMMDD.md`
-   `rag-platform-regression-YYYYMMDD.md`

## Report Template

Copy for each validation run:

``` markdown
# <Milestone> — Validation Report

## Execution
- Date/time:
- Milestone:
- Git commit SHA:
- Working tree clean: Yes / No
- Environment: OS / Python / uv

## Automated Checks
- Pytest: PASS / FAIL / NOT RUN
- Test summary: passed / failed / skipped / errors
- Ruff: PASS / FAIL / NOT RUN
- Mypy: PASS / FAIL / NOT RUN

## API Validation
- GET /health: PASS / FAIL / NOT RUN
- POST /query: PASS / FAIL / NOT RUN
- Live provider validation: PASS / FAIL / NOT RUN
- Provider/model:

## Evidence
- Log directory:
- JUnit XML:
- Relevant issue/traceback:

## Findings
- Defects found:
- Fixes applied:
- Known limitations:
- Deferred checks:

## Overall Result
- PASS / FAIL / PASS WITH DOCUMENTED LIMITATIONS

## Sign-off
- Validation performed by:
- Milestone completion decision:
```

## Result Definitions

-   `PASS`: executed and met acceptance criteria.
-   `FAIL`: executed and failed.
-   `NOT RUN`: not executed.
-   `PASS WITH DOCUMENTED LIMITATIONS`: required checks passed and
    remaining limitations were explicitly accepted.

Never mark a check passed based only on code review or a previous run.

## Evidence Location

Reference the matching local log folder,
e.g. `logs/test-results/20261228_230000/`. The Markdown report is the
durable summary; logs may remain ignored by Git.
