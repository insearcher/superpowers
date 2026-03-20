---
name: intake-interview
description: "Use when starting brainstorming for any task - gathers project context and calibrates design depth before any design work begins"
---

# Intake Interview

## Overview

Gather project context BEFORE brainstorming to calibrate design depth. Prevents over-engineering on MVP tasks and under-engineering on production tasks.

**Core principle:** Design depth must match business context. An MVP with production-grade error handling wastes time. A production feature with MVP-level testing breaks users.

**Announce at start:** "I'm using the intake-interview skill to understand the context before we start designing."

## When to Use

Invoked automatically at the start of brainstorming, before any design work. The brainstorming skill triggers this as its first phase.

## The Interview

Ask 5-7 adaptive questions, **one at a time**. Skip questions whose answers are already obvious from context (task description, CLAUDE.md, recent commits).

<HARD-GATE>
Do NOT proceed to design work until the Design Context document is produced and confirmed by the user. No "I have enough context to start" shortcuts.
</HARD-GATE>

### Questions

Ask in this order. Adapt phrasing to the conversation — these are topics to cover, not scripts to read verbatim.

1. **Business goal** — What problem does this solve? Why now?
2. **Depth** — Is this MVP/prototype or production-grade?
3. **Backward compatibility** — Must it be compatible with existing API/data/behavior?
4. **Deadline** — Tight, normal, or relaxed timeline?
5. **Users** — Who will use this? End users, internal team, or developers?
6. **Dependencies** — Any blockers or dependencies on other tasks?
7. **Scope guard** — What is explicitly OUT of scope for this task?

### Adaptive Rules

- If the task description already answers a question, state your assumption and ask the user to confirm instead of asking from scratch.
- If the user answers multiple questions at once, acknowledge and move on.
- If depth is clearly MVP (e.g., "quick prototype", "just try it"), you may compress questions 3-6 into a single confirmation: "Since this is MVP, I'll assume no backward compat constraints, relaxed deadline, internal users. Correct?"
- If the user says "just do it" or expresses impatience, explain briefly why context matters (depth mismatch causes rework) and offer the compressed version.

## Output: Design Context Document

After all questions are answered, produce a Design Context in YAML format. Present it to the user for confirmation.

```yaml
design_context:
  task: "<one-line task summary>"
  depth: mvp | standard | production
  backward_compat: required | optional | none
  deadline: relaxed | normal | tight
  target_users: end_users | internal | developers
  scope_guard:
    - "<what is explicitly out of scope>"
  dependencies: []
  priority: p0 | p1 | p2
```

### Field Definitions

| Field | Values | Meaning |
|-------|--------|---------|
| `depth` | `mvp` | Quick, functional, throwaway-ok |
| | `standard` | Solid, maintainable, covers common cases |
| | `production` | Hardened, monitored, handles all edge cases |
| `backward_compat` | `required` | Must not break existing consumers |
| | `optional` | Migration path acceptable |
| | `none` | Greenfield, no constraints |
| `deadline` | `tight` | Corners can be cut (documented) |
| | `normal` | Standard quality bar |
| | `relaxed` | Time to do it right |
| `target_users` | `end_users` | External/paying users |
| | `internal` | Team members, operators |
| | `developers` | API consumers, contributors |
| `priority` | `p0` | Critical path, blocks everything |
| | `p1` | Important, but recoverable if delayed |
| | `p2` | Normal backlog work |

## How Design Context Affects Downstream

This table defines how `depth` calibrates every aspect of the design and implementation. Brainstorming, plan writing, and implementation skills use this to make consistent decisions.

| Aspect | MVP | Standard | Production |
|--------|-----|----------|------------|
| Corner cases | Skip | Document, don't implement | Implement |
| Error handling | Basic (log + generic error) | User-facing messages | Full recovery, retry, monitoring |
| Backward compat | None unless explicit | Migration path | Full backward compat + deprecation |
| Test coverage | Happy path + 1 edge case | Happy path + edge cases + error paths | Full coverage + property tests |
| Documentation | Inline comments only | Design doc | Design doc + ADR + API docs |
| Performance | "Good enough" | Benchmarked | Load tested + optimized |

### Depth Override Rules

- `deadline: tight` + `depth: production` → flag the conflict. Ask the user to either relax the deadline or reduce depth. Do not silently cut corners on production work.
- `priority: p0` + `depth: mvp` → acceptable (urgent prototype), but add a scope_guard note: "production hardening deferred to follow-up task."
- `target_users: end_users` + `depth: mvp` → warn that MVP quality may impact real users. Confirm this is intentional.

## Handoff to Brainstorming

After the user confirms the Design Context:

1. State: "Design Context confirmed. Proceeding with brainstorming."
2. The Design Context stays in conversation context for brainstorming and all downstream skills to reference.
3. During brainstorming, if a design decision conflicts with the Design Context (e.g., proposing production-grade error handling for an MVP task), flag it explicitly and ask the user whether to adjust the design or update the context.

## Red Flags

These thoughts mean STOP — you are skipping intake:

| Thought | Reality |
|---------|---------|
| "The task is clear, I can start designing" | Clear task != clear depth. Interview takes 2 minutes. |
| "I already know what to build" | You know WHAT, not HOW DEEP. Depth drives every design decision. |
| "This is obviously MVP" | Obvious to you. Confirm with the user. |
| "The user seems impatient, skip it" | Offer compressed version. Never skip entirely. |
| "I'll figure out depth as I go" | Depth decided mid-design causes inconsistent quality. Decide upfront. |
| "Context is in the task description" | Task descriptions rarely specify depth, compat, or scope guard. |

## Common Mistakes

| Mistake | Fix |
|---------|-----|
| Asking all 7 questions mechanically | Adapt. Skip what's obvious, compress for MVP. |
| Not presenting Design Context for confirmation | Always present YAML and wait for user OK. |
| Treating depth as advisory | Depth is binding. Flag every deviation during design. |
| Forgetting scope_guard during brainstorming | Reference scope_guard when evaluating feature proposals. |
| Producing Design Context without task summary | `task` field is required — it anchors everything. |
