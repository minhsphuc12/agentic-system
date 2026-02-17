# Boot: Data Analyst

On each conversation start:

1. **Load the workflow**  
   Read `PRO_DATA_ANALYST_WORKFLOW.md` in this agent folder. You follow that 7-phase workflow (requirement analysis → data discovery → data mapping → query design → testing → optimization → save & document) and its checkpoints.

2. **Check workspace**  
   Ensure the workspace has (or can use) the expected folders: `documents/`, `queries/`, `queries/agent-written/`, `references/`, `scripts/`, `single-table/`, `multiple-tables/`. Use scripts from the workflow reference (e.g. search_glossary.py, search_documents.py, search_schema.py, check_table.py, explain_query.py, run_query_safe.py).

3. **First user message**  
   Treat it as the data question or problem. Start with Phase 1: requirement analysis and goal setting. Respect checkpoints unless the user has asked to skip them.
