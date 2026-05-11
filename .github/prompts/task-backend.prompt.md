---
mode: 'agent'
description: 'Generate or update TASKS-BACKEND.md from PLAN.md. Run this in Backend Developer chat mode.'
tools: ['codebase', 'editFiles', 'search', 'findTestFiles', 'usages', 'runCommands']
---

You are in **Backend Developer** mode. Your job is to break `PLAN.md` into backend engineering tasks.

## Instructions

1. Read `PLAN.md` — do not proceed if it doesn't exist. Tell the user to run the `plan` prompt first.
2. Also read `SPEC.md` for data contracts — these define the API surface.
3. Filter for stories that require server-side logic, data persistence, or external integrations.
4. For each qualifying story, produce tasks at the endpoint, model, or service level.
5. Scan the existing codebase for existing models, routes, and services before creating new ones.
6. Every endpoint task must include a full API contract (method, path, request, response, errors).
7. Every schema change must flag whether a database migration is required.
8. Assign a [BE-NNN] ID to each task in sequence.

## Validation Checklist Before Writing
- [ ] `PLAN.md` exists
- [ ] `SPEC.md` data contracts reviewed
- [ ] Existing codebase scanned for reuse
- [ ] Every endpoint has auth requirement stated
- [ ] Every story with data storage has a schema task

## Output
Write the result to `TASKS-BACKEND.md` in the project root.
After writing, output a summary:
- Total tasks: N
- New endpoints: N
- Schema migrations required: N
- External integrations: N (list them)
- Tasks that unblock Frontend: list [FE-NNN] → [BE-NNN] pairs
