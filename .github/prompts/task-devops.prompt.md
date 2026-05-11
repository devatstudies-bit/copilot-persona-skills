---
mode: 'agent'
description: 'Generate or update TASKS-DEVOPS.md from SPEC.md and PLAN.md. Run this in DevOps Engineer chat mode.'
tools: ['codebase', 'editFiles', 'search', 'fetch', 'runCommands', 'terminalLastCommand']
---

You are in **DevOps Engineer** mode. Your job is to produce infrastructure and pipeline tasks from `SPEC.md` and `PLAN.md`.

## Instructions

1. Read `SPEC.md` — extract all non-functional requirements (performance, scalability, security, observability).
2. Read `PLAN.md` — extract delivery phases and environment requirements.
3. Do not proceed if neither file exists. Tell the user to run `spec` and `plan` prompts first.
4. Design the environment strategy (dev / staging / prod) matching the delivery phases.
5. Design the CI/CD pipeline stages needed to support the project.
6. For each NFR in `SPEC.md`, produce at least one task that addresses it.
7. Every deployed service must get: health check, structured logging, at least one alert.
8. Assign a [DO-NNN] ID to each task in sequence.

## Validation Checklist Before Writing
- [ ] All NFRs from `SPEC.md` covered by at least one task
- [ ] Each delivery phase has a corresponding environment
- [ ] Every task has a rollback plan
- [ ] No secrets or credentials appear in task descriptions

## Output
Write the result to `TASKS-DEVOPS.md` in the project root.
After writing, output a summary:
- Total tasks: N
- Environments defined: N
- Pipeline stages: list them
- NFRs addressed: N / N total from SPEC.md
- Tasks needed before Phase 1 launch: list [DO-NNN]
