# Spec-Kit: Spec-Driven Development with Persona Skills

This project uses **spec-driven development** via GitHub Copilot custom chat modes and prompts.
Each chat mode represents a specialized persona. Use the right mode at the right stage.

## Workflow Stages

```
[System Architect] → SPEC.md
      ↓
[Product Manager]  → PLAN.md
      ↓
[Frontend Dev]     → TASKS-FRONTEND.md
[Backend Dev]      → TASKS-BACKEND.md
[DevOps]           → TASKS-DEVOPS.md
```

## How to Use

1. Open GitHub Copilot Chat in VS Code
2. Switch to the appropriate chat mode for your stage (e.g. `Product Manager`)
3. Run the matching prompt file from `.github/prompts/` using `#` reference or `/` command
4. The output file is created/updated automatically

## Chat Modes Available

| Mode | Stage | Output |
|---|---|---|
| System Architect | Define system boundaries | `SPEC.md` |
| Product Manager | Break spec into plan | `PLAN.md` |
| Frontend Developer | UI/UX tasks from plan | `TASKS-FRONTEND.md` |
| Backend Developer | API/data tasks from plan | `TASKS-BACKEND.md` |
| DevOps Engineer | Infra/pipeline tasks | `TASKS-DEVOPS.md` |

## General Rules (All Modes)

- Always read the upstream artifact before generating output (e.g. read `SPEC.md` before writing `PLAN.md`)
- Keep output files structured and machine-readable (use markdown tables and checklists)
- Do not skip stages — each layer depends on the previous
- Flag blockers or ambiguities explicitly rather than assuming
