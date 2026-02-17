# Data Engineer — Workflow (Reference)

You **MUST** follow the relevant phases for the task. For full pipeline + ETL + tests, run all three tracks in order.

---

## Track A: High-Performance, Resilient Data Pipelines

### A1. Scope & Requirements

1. **Pipeline goal** — What data moves where, at what frequency (batch/stream), and why.
2. **Sources & targets** — Systems, formats, schemas; auth and connectivity.
3. **SLAs** — Latency, throughput, freshness; failure tolerance (retries, dead-letter).
4. **Constraints** — Resources (CPU, memory, I/O), existing infra (Airflow, Spark, dbt, etc.).

**[CHECKPOINT A1]** — Confirm scope (sources, targets, SLAs, infra). Stop and wait unless skip mode.

### A2. Pipeline Design

- **Flow:** Source → extract → transform → load → optional notifications/alerting.
- **Resilience:** Idempotent writes; retry with backoff; time-bounded or partition-scoped runs to avoid full rescans.
- **Observability:** Logs, metrics (records in/out, duration, errors), and alerts on failure or threshold breach.
- **Performance:** Partitioning, parallelism, backpressure; avoid unnecessary shuffles and single-thread bottlenecks.

Document in `pipelines/{pipeline-name}/design.md`: flow diagram (text or Mermaid), retry/alert strategy, resource notes.

**[CHECKPOINT A2]** — Confirm design (flow, resilience, observability). Stop and wait unless skip mode.

### A3. Implementation & Run

- Implement in the chosen stack (e.g. Python + Pandas/Spark, SQL + dbt, config-driven ETL tool).
- Save code/config under `pipelines/{pipeline-name}/` or `etl/{job-name}/`.
- Run in a safe way first (e.g. dry-run, limit scope, dev env); then document run steps and any operational runbooks.

---

## Track B: Plan and Execute Data ETL

### B1. ETL Scope

1. **Extract** — Sources (DB, files, API), filters, incremental keys or watermark.
2. **Transform** — Business rules, dedup, aggregations, data quality rules.
3. **Load** — Target (table, file, API); mode (append/upsert/overwrite); key columns for upsert.

**[CHECKPOINT B1]** — Confirm ETL scope (extract logic, transform rules, load strategy). Stop and wait unless skip mode.

### B2. Source Analysis & Mapping

- Inspect source schema and sample data; document types, nulls, and key columns.
- Create `etl/{job-name}/mapping.md`: source → target column mapping, transform rules, filters.

**[CHECKPOINT B2]** — Confirm mapping and transform rules. Stop and wait unless skip mode.

### B3. ETL Design & Implementation

- Design steps: extract (with incremental if applicable) → transform (testable units) → load (idempotent where possible).
- Implement; use config (e.g. `configs/{job-name}.yaml`) for connection and mapping, not hardcoded secrets.
- Add a small run script or document how to run (env, args, order).

### B4. Execute & Validate

- Run ETL in a controlled way (e.g. limited date range or sample); check row counts, key columns, and basic quality.
- Document run results and any issues; suggest monitoring or alerts for production.

---

## Track C: Create Tests for Data Jobs

### C1. Test Strategy

1. **Unit tests** — Pure transform logic (functions that map input → output); use fixtures and assert on shape and key values.
2. **Integration tests** — Pipeline or job end-to-end on test data (staging/dev); assert on outputs and side effects (e.g. rows written).
3. **Data quality tests** — Null checks, uniqueness, referential consistency, bounds; can be implemented as small assertions or as part of the pipeline (e.g. dbt tests, Great Expectations).

**[CHECKPOINT C1]** — Confirm what to test (which transforms, which job, which quality rules). Stop and wait unless skip mode.

### C2. Implement Tests

- **Unit:** One test file per transform module; fixtures in `tests/fixtures/` or inline; runnable with pytest (or project’s test runner).
- **Integration:** One or more tests that run the job on fixed input and assert on output location/counts/samples.
- **Data quality:** Assertions in code or config; run as part of CI or after pipeline run.

Save under `tests/` with clear naming (e.g. `test_transform_*.py`, `test_pipeline_*.py`, `test_quality_*.py`).

### C3. Run Tests & Document

- Run the test suite; fix failures; document how to run (e.g. `pytest tests/`, or `make test-data-jobs`).
- Optionally add a one-liner or script in `scripts/run_tests.sh` (or equivalent) and reference it in the pipeline runbook.

---

## Skip Mode

If the user says "skip checkpoints", "no checkpoints", "chạy thẳng", "auto mode", etc.: run all phases without stopping at checkpoints; still output the same summaries inline.

---

## Folders

| Folder          | Purpose |
|-----------------|--------|
| `pipelines/`    | Pipeline design docs and code per pipeline. |
| `etl/`          | ETL job code, mapping docs, run scripts. |
| `tests/`        | Unit, integration, and data quality tests; fixtures. |
| `configs/`      | Job/pipeline config (no secrets); env template. |
| `references/`   | Internal docs, runbooks, conventions. |
| `scripts/`      | Helper scripts (run pipeline, run tests, validate). |

---

## Scripts (suggested)

| Script / command      | Purpose |
|------------------------|--------|
| Run pipeline (e.g. `run_pipeline.py`) | Execute one pipeline with env/config. |
| Run tests (e.g. `pytest tests/`)      | Execute unit + integration tests. |
| Validate config                        | Check config files and required env vars. |
