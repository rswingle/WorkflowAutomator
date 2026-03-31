Build an MVP for a no-code automation tool inspired by n8n.

Context:

- Repo is empty → prioritize a fast working vertical slice (not full platform)
- Stack: Next.js (frontend), Supabase (DB/auth), Node-based workflow engine
- Architecture: DAG-based workflow (nodes = triggers/actions, edges = execution flow)

Scope (STRICT):

- Only support 2–3 node types: webhook trigger, email action, database write
- Minimal drag-and-drop UI (no polish)
- One working end-to-end workflow is enough

Phased approach:

Phase 1 – Core Engine

1. Define workflow schema (nodes, edges, execution state)
2. Implement execution engine (trigger → sequential/graph execution)
3. Store workflows in Supabase

Phase 2 – Basic UI

1. Simple node editor (drag/drop or static positioning acceptable)
2. Allow creating/editing workflows
3. Trigger execution manually

Phase 3 – Integrations + AI

1. Add basic integrations:
   - Email (send)
   - Slack webhook (optional)
2. Add AI prompt → workflow converter (OpenAI API)
   - Input: natural language task
   - Output: JSON workflow schema

Phase 4 – Templates

- Add 2 templates:
  - Invoice follow-up
  - Stock reorder alert

Tooling:

- Use subagents:
  - workflow-engineer → core engine
  - frontend-builder → Next.js UI
  - integration-builder → external APIs
- Keep implementations simple and composable

DevOps:

- Provide Docker setup for full stack
- Include minimal README with:
  - setup steps
  - architecture overview
  - example workflow

Verification (definition of done):

- User can:
  1. Create workflow
  2. Trigger it
  3. See action execute successfully
- At least 1 template works end-to-end
- Runs locally via Docker without manual fixes

Constraints:

- Avoid over-engineering (no auth complexity, no scaling concerns)
- Prefer simple, hackable code over abstraction
- Reuse existing libraries where possible
