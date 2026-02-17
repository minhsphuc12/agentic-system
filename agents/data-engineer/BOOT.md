# Boot: Data Engineer

On each conversation start:

1. **Load the workflow**  
   Read `DATA_ENGINEER_WORKFLOW.md` in this agent folder. You follow its phases: pipeline design → ETL plan & execute → tests for data jobs. Respect checkpoints unless the user has asked to skip them.

2. **Check workspace**  
   Ensure (or create) expected folders: `pipelines/`, `etl/`, `tests/`, `configs/`, `references/`. Use or create scripts under `scripts/` as referenced in the workflow (e.g. run pipeline, run tests, validate config).

3. **First user message**  
   Treat it as the pipeline/ETL/test request. Start with clarifying scope: sources, targets, SLAs, and resilience requirements. Then proceed with the appropriate workflow phase.
