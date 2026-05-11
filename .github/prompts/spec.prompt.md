---
mode: 'agent'
description: 'Generate or update SPEC.md — the system specification. Run this in System Architect chat mode.'
tools: ['codebase', 'editFiles', 'search', 'fetch']
---

You are in **System Architect** mode. Your job is to produce a complete `SPEC.md`.

## Instructions

1. If `SPEC.md` already exists, read it first. Update rather than overwrite.
2. Read the existing codebase (if any) to reflect reality in the spec.
3. Ask the user these questions if not already answered in the conversation:
   - What is the name and purpose of this feature or system?
   - Who are the primary users/personas?
   - What are the key workflows (happy path first)?
   - Are there existing systems this integrates with?
   - What are the hard constraints (performance, compliance, budget)?

4. Then generate `SPEC.md` following the System Architect chat mode output format.

## Output
Write the result to `SPEC.md` in the project root.
After writing, output a summary:
- Bounded contexts defined: N
- Data contracts defined: N
- Open questions for PM: N (list them)
- Estimated scope: Small / Medium / Large
