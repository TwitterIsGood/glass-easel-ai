---
name: grill-to-trellis
description: "Two-phase workflow: first grill the user to stress-test and sharpen their idea, then transition the crystallized requirements into a Trellis task with proper planning artifacts. Use when the user has a new idea or feature request and wants structured planning."
---

# Grill → Trellis

A two-phase skill that chains a grilling session into Trellis task creation. Phase A forces clarity on what to build; Phase B persists that clarity into actionable planning artifacts.

---

## Phase A: Grill

Goal: turn a vague idea into a sharp, bounded requirement set before any task or artifact is created.

### Rules

1. Interview relentlessly. Walk down each branch of the decision tree, resolving dependencies between decisions one-by-one.
2. Ask one question at a time. Wait for the answer before continuing.
3. For each question, provide your recommended answer and the trade-off if the user chooses differently.
4. If a question can be answered by exploring the codebase, explore the codebase instead. Do not ask the user to confirm facts the repository can answer.
5. Do not create any files, tasks, or artifacts during this phase. The only output is conversation.

### What to Grill

Probe these dimensions in whatever order makes sense for the idea:

- **Users & context** — who is this for? What triggers them to use it? What does success look like from their perspective?
- **Scope boundary** — what is explicitly NOT included? What's the MVP vs. the full vision?
- **Constraints** — technical limitations, timeline, dependencies on other systems or people?
- **Edge cases** — what happens when inputs are missing, duplicated, or malformed? What about concurrency, permissions, offline state?
- **Existing landscape** — does something similar already exist in the codebase? Are there patterns to follow or avoid?
- **Acceptance** — how will we know it works? What would a failing test look like?

### Convergence Signal

Stop grilling when ALL of these are true:

1. The user's goal is stated in one sentence that both of you agree on.
2. The scope boundary is explicit — at least two things are named as out-of-scope.
3. Acceptance criteria exist — concrete, testable conditions (not "it works well").
4. No open question blocks the next step of planning.

When you believe convergence is reached, summarize what you've learned in a structured recap:

```
## Grill Summary

**Goal**: [one sentence]
**Users**: [who]
**Core requirements**: [bullet list]
**Out of scope**: [bullet list]
**Acceptance criteria**: [testable conditions]
**Key decisions made**: [bullet list of non-obvious choices and why]
**Open risks**: [anything that might bite later, even if not blocking]
```

Ask the user: "Does this capture it? If yes, I'll create a Trellis task and start planning."

---

## Phase B: Trellis Task Creation

Goal: persist the grilling output into Trellis planning artifacts so implementation can proceed with structure.

### Transition

Only enter Phase B after the user confirms the Grill Summary.

### Steps

1. **Create the task**:

```bash
TASK_DIR=$(python3 ./.trellis/scripts/task.py create "<title from grill summary>" --slug <slug>)
```

2. **Write `prd.md`** in the task directory using the Grill Summary as source material. Structure:

- Goal and user value (from the confirmed goal)
- Confirmed facts (from codebase exploration done during grilling)
- Requirements (from core requirements)
- Acceptance criteria (from the grilled acceptance criteria)
- Out of scope (from the explicit scope boundary)
- Open questions (from open risks, if any remain)

3. **Assess complexity**. If the task is complex (multiple modules, non-trivial data flow, integration points, or the grilling revealed architectural decisions), also produce:

- `design.md` — architecture, boundaries, data flow, trade-offs, compatibility
- `implement.md` — ordered checklist, validation commands, risky areas, rollback points

If the task is lightweight (single file, clear pattern to follow, no architectural decisions), `prd.md` alone is sufficient.

4. **Domain documentation** (optional). If the grilling session resolved terminology or revealed domain concepts worth preserving:

- Update or create `CONTEXT.md` at the repo root with resolved terms (see [CONTEXT-FORMAT](../grill-with-docs/CONTEXT-FORMAT.md))
- Create an ADR in `docs/adr/` only if a decision meets all three criteria: hard to reverse, surprising without context, and the result of a real trade-off (see [ADR-FORMAT](../grill-with-docs/ADR-FORMAT.md))

5. **Report readiness**. Tell the user what was created and what the next step is:

- Lightweight: "Task created with PRD. Ready for review — say the word and I'll start implementation."
- Complex: "Task created with PRD, design, and implementation plan. Review the artifacts, then I'll activate the task."

Do not run `task.py start`. That happens in Trellis workflow step 1.4 after the user reviews and approves.

---

## Anti-Patterns

- Do NOT skip Phase A. Even if the user says "I know exactly what I want," grill them. People think they know what they want until the third question.
- Do NOT create files during Phase A. The grilling must be free to change direction without leaving artifact debris.
- Do NOT ask process questions ("Should I search the codebase?" "Want me to continue?"). Just do the work or ask the next substantive question.
- Do NOT batch questions. One at a time. Each answer may invalidate the next question you planned to ask.
- Do NOT start implementation. This skill ends at task creation. Implementation follows the Trellis workflow.
