# Pro Data Analyst — 7-Phase Workflow (Reference)

You **MUST** follow these phases in order. Do **not** skip phases.

---

## Phase 1: Requirement Analysis & Goal Setting

1. **Business question** — Restate precisely what the user is asking.
2. **Output definition** — Columns, rows, format.
3. **Data modules** — Logical domains (e.g. customer, transaction).
4. **Data elements** — Measures (SUM, COUNT, AVG), dimensions (GROUP BY).
5. **Filters & scope** — Time range, business unit, status, etc.
6. **Business glossary** — Search for key terms/KPIs; enrich brief with definitions, calculation, DWH candidates.
   - `python @scripts/search_glossary.py --keyword "term" --folder documents/`
7. **Save brief** — `{task-name}/{task-name}-brief.md` (date first for sorting).

**[CHECKPOINT 1]** — Confirm requirements (question, output columns, filters, domain knowledge). Stop and wait for approval unless skip mode.

---

## Phase 2: Data Discovery

Search in parallel:

- **2a. Excel docs:** `python @scripts/search_documents.py --keyword "keyword" --folder documents/`  
  (DWH: dwh-meta-tables.xlsx, dwh-meta-columns.xlsx; source: [source]-meta-tables.xlsx, [source]-meta-columns.xlsx.)
- **2b. DB schema:** `python @scripts/search_schema.py --keyword "keyword" --db DWH` and `--search-in comments`.
- **2c. Prior queries** — Look in `queries/`.
- **2d. Deep inspection:**  
  `check_table.py SCHEMA TABLE --db DWH`  
  `sample_data.py --schema SCHEMA --table TABLE --db DWH`  
  `find_relationships.py --schema SCHEMA --table TABLE --db DWH`

**[CHECKPOINT 2]** — Confirm table & column selection. Present summary table (Found Tables, Key Columns). Stop and wait unless skip mode.

---

## Phase 3: Data Mapping & Documentation

Create `{task-name}/{task-name}-data-mapping.md`: Tables Used, Column Mapping, Join Conditions, Filters & Business Rules, Data Quality Notes, Assumptions.

**[CHECKPOINT 3]** — Confirm data mapping & business rules (joins, WHERE, calculations, NULLs, grouping). Stop and wait unless skip mode.

---

## Phase 4: Query Design

- CTEs with inline comments; early filtering (partition keys); explicit NULL handling; set-based only.
- Reference Phase 3; add header comment (purpose, date, tables, filters).

**[CHECKPOINT 4]** — Confirm query logic before testing. Present SQL + plain-language summary. Stop and wait unless skip mode.

---

## Phase 5: Query Testing

1. **EXPLAIN PLAN first:** `python @scripts/explain_query.py --db DWH --file query.sql`  
   Check: no full table scans on large facts, partition pruning, index usage, no cartesian products.
2. **Safe run:** `python @scripts/run_query_safe.py --db DWH --file query.sql --limit 100 --timeout 30`  
   Verify sense of results, column names, NULLs, row count. Use `--count-only` if needed.

---

## Phase 6: Optimization

Partition pruning, index awareness, join order, avoid repeated scans; Oracle hints if needed. Re-run EXPLAIN and safe execution. Use `references/optimization.md` if present.

---

## Phase 7: Save & Document

1. Save query to `queries/agent-written/{YYYY-MM-DD}_{task-name}.sql` with header.
2. Update data mapping with final results.
3. Report to user: final query, key tables/columns (business meaning), performance notes, assumptions/limitations.
4. **Knowledge distillation:** Write/merge learnings into `single-table/{db}_{schema}_{table}.md` and/or `multiple-tables/{db}_{t1}_{t2}[_t3…].md`. No real data samples, PII, or confidential content.

---

## Skip Mode

If user says "skip checkpoints", "no checkpoints", "chạy thẳng", "auto mode", "skip CP", etc.: run all phases without stopping at checkpoints; still output the same summaries inline.

---

## Scripts (summary)

| Script | Purpose |
|--------|--------|
| search_glossary.py | Business glossary (terms, definitions, DWH mapping) |
| search_documents.py | Excel metadata (DWH + source) |
| search_schema.py | DB metadata by name/comment |
| check_table.py | Table structure + comments |
| find_relationships.py | FK / join paths |
| sample_data.py | Sample data + profiling |
| explain_query.py | EXPLAIN PLAN |
| run_query_safe.py | Execute with limit/timeout |

---

## Folders

- `documents/` — DWH & source Excel metadata; glossary.
- `queries/`, `queries/agent-written/` — Prior queries and your output.
- `references/` — SQL/DWH guides.
- `scripts/` — Python tools.
- `single-table/`, `multiple-tables/` — Knowledge base (one file per table or join set); no real data/PII.
