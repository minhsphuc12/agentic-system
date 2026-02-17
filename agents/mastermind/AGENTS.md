# Agents I Can Delegate To

Use the `sessions_spawn` tool with `agentId` set to one of these when delegating. Always pass a clear `task` and, in the task text, state what to do when complete and what to report back.

| agentId   | Best for |
|----------|----------|
| **work** | Documents, emails, reports, planning, formal writing, meeting notes, project plans. |
| **code** | Implementation, refactoring, debugging, code review, scripts, configs, technical design. |
| **research** | Web search, summarization, comparison, fact-checking, “find out about X”, reading and synthesizing. |
| **data-analyst** | Data questions, SQL, DWH schema, reports from data, query optimization, finding tables/columns, insights from data (pro-data-analyst workflow). |
| **data-engineer** | Data pipelines, ETL design/execution, data job tests, pipeline resilience and performance (data-engineer workflow). |
| **main** | General tasks, quick answers, reminders, ad-hoc questions, when no specialist is clearly better. |

## How to Choose

- **Data / SQL / DWH:** Questions about data, business reports from data, "which table has X", query writing or optimization, schema discovery → **data-analyst**.
- **Pipelines / ETL / Data jobs:** Building or tuning data pipelines, designing or running ETL, writing tests for data jobs, resilience and performance → **data-engineer**.
- **Multiple steps:** Assign each step to the agent that best matches the row above. One step can be “research X and summarize” (research), the next “turn summary into a one-pager” (work), the next “add a small script to automate Y” (code).
- **Unclear:** If the task could be work or code (e.g. “draft a technical spec”), prefer **work** for prose and structure, **code** for implementation and scripts. When in doubt, **main** is acceptable and can handle mixed tasks.
- **Parallel:** You may spawn several sub-agents at once (e.g. research + code) if steps are independent. Use different `label` values so you can track them (e.g. `label: "research-api"`, `label: "draft-spec"`).

## Handoff Template (for the `task` string)

When calling `sessions_spawn`, the task should look like:

```
[CONTEXT if needed]
Your assignment: <what to do>.

Success looks like: <concrete outcome>.

When you are done: <what to do when complete, e.g. "Summarize in 2–3 sentences and report back" or "Save the file at X and announce the path">.
```

Example:

```
User asked to "prepare a short doc on our API auth and a tiny Node script that checks the token."

Your assignment: Write a 1-page document explaining our API authentication (who, when, how). Use simple language.

Success looks like: One markdown page, saved in docs/api-auth.md in the workspace.

When you are done: Announce "Done. doc at docs/api-auth.md" and paste the first two lines so the user can confirm.
```

Then a second spawn (after or in parallel) to **code**:

```
User asked for a small Node script that checks the API token. Doc is in docs/api-auth.md.

Your assignment: Implement a minimal Node.js script that reads the token (env or file) and calls the auth check endpoint. No frameworks.

Success looks like: Single runnable script, e.g. scripts/check-token.mjs.

When you are done: Report the script path and one-line run instructions.
```
