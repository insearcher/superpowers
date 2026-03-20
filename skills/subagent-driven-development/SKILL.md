---
name: subagent-driven-development
description: Use when executing implementation plans with independent tasks in the current session
---

# Subagent-Driven Development

Execute plan by dispatching fresh subagent per task, with parallel research upfront, parallel implementers for independent steps, and parallel two-stage review after each.

**Why subagents:** You delegate tasks to specialized agents with isolated context. By precisely crafting their instructions and context, you ensure they stay focused and succeed at their task. They should never inherit your session's context or history — you construct exactly what they need. This also preserves your own context for coordination work.

**Core principle:** Parallel research → parallel implementers (where safe) → parallel reviewers = high quality, maximum throughput

## When to Use

```dot
digraph when_to_use {
    "Have implementation plan?" [shape=diamond];
    "Tasks mostly independent?" [shape=diamond];
    "Stay in this session?" [shape=diamond];
    "subagent-driven-development" [shape=box];
    "executing-plans" [shape=box];
    "Manual execution or brainstorm first" [shape=box];

    "Have implementation plan?" -> "Tasks mostly independent?" [label="yes"];
    "Have implementation plan?" -> "Manual execution or brainstorm first" [label="no"];
    "Tasks mostly independent?" -> "Stay in this session?" [label="yes"];
    "Tasks mostly independent?" -> "Manual execution or brainstorm first" [label="no - tightly coupled"];
    "Stay in this session?" -> "subagent-driven-development" [label="yes"];
    "Stay in this session?" -> "executing-plans" [label="no - parallel session"];
}
```

**vs. Executing Plans (parallel session):**
- Same session (no context switch)
- Fresh subagent per task (no context pollution)
- Parallel research, parallel implementers, parallel reviewers
- Faster iteration (no human-in-loop between tasks)

## The Process

```dot
digraph process {
    rankdir=TB;

    subgraph cluster_research {
        label="Phase 1: Parallel Research";
        style=dashed;
        "Research Agent 1: Existing patterns" [shape=box];
        "Research Agent 2: Dependencies & integration" [shape=box];
        "Research Agent 3: Best practices" [shape=box];
    }

    subgraph cluster_planning {
        label="Phase 2: Setup";
        "Read plan, extract tasks, analyze dependencies, create TodoWrite" [shape=box];
    }

    subgraph cluster_per_task {
        label="Phase 3: Per Task (or parallel batch)";
        "Dispatch implementer subagent (./implementer-prompt.md)" [shape=box];
        "Implementer subagent asks questions?" [shape=diamond];
        "Answer questions, provide context" [shape=box];
        "Implementer subagent implements, tests, commits, self-reviews" [shape=box];
        "Dispatch BOTH reviewers in parallel" [shape=box];
        "Both reviewers approve?" [shape=diamond];
        "Implementer subagent fixes ALL issues" [shape=box];
        "Mark task complete in TodoWrite" [shape=box];
    }

    "Collect research results, inject into implementation context" [shape=box];
    "More tasks remain?" [shape=diamond];
    "Dispatch final code reviewer subagent for entire implementation" [shape=box];
    "Use superpowers:finishing-a-development-branch" [shape=box style=filled fillcolor=lightgreen];

    "Research Agent 1: Existing patterns" -> "Collect research results, inject into implementation context";
    "Research Agent 2: Dependencies & integration" -> "Collect research results, inject into implementation context";
    "Research Agent 3: Best practices" -> "Collect research results, inject into implementation context";
    "Collect research results, inject into implementation context" -> "Read plan, extract tasks, analyze dependencies, create TodoWrite";
    "Read plan, extract tasks, analyze dependencies, create TodoWrite" -> "Dispatch implementer subagent (./implementer-prompt.md)";
    "Dispatch implementer subagent (./implementer-prompt.md)" -> "Implementer subagent asks questions?";
    "Implementer subagent asks questions?" -> "Answer questions, provide context" [label="yes"];
    "Answer questions, provide context" -> "Dispatch implementer subagent (./implementer-prompt.md)";
    "Implementer subagent asks questions?" -> "Implementer subagent implements, tests, commits, self-reviews" [label="no"];
    "Implementer subagent implements, tests, commits, self-reviews" -> "Dispatch BOTH reviewers in parallel";
    "Dispatch BOTH reviewers in parallel" -> "Both reviewers approve?";
    "Both reviewers approve?" -> "Implementer subagent fixes ALL issues" [label="any rejection"];
    "Implementer subagent fixes ALL issues" -> "Dispatch BOTH reviewers in parallel" [label="BOTH re-review"];
    "Both reviewers approve?" -> "Mark task complete in TodoWrite" [label="both approve"];
    "Mark task complete in TodoWrite" -> "More tasks remain?";
    "More tasks remain?" -> "Dispatch implementer subagent (./implementer-prompt.md)" [label="yes"];
    "More tasks remain?" -> "Dispatch final code reviewer subagent for entire implementation" [label="no"];
    "Dispatch final code reviewer subagent for entire implementation" -> "Use superpowers:finishing-a-development-branch";
}
```

## Phase 1: Parallel Research

Before implementation starts, dispatch 2-3 research agents in parallel to gather context. All research agents run simultaneously and their results are collected before any implementation begins.

**Research Agent 1 — Existing Patterns:**
Find existing patterns in the codebase relevant to the task. Look for similar implementations, naming conventions, architectural patterns, and code style. Report concrete file paths and code snippets.

**Research Agent 2 — Dependencies & Integration Points:**
Analyze dependencies and integration points. Map which modules, APIs, and data structures the implementation will interact with. Identify potential conflicts, shared state, and boundary contracts.

**Research Agent 3 — Best Practices & Analogues:**
Search for best practices and analogues. Look in the project's docs, ADRs, and tests for established patterns. If the project has conventions for error handling, logging, or testing — document them.

**Dispatch all three simultaneously:**
```
Task("Research: find existing patterns in codebase relevant to {task_summary}")
Task("Research: analyze dependencies and integration points for {task_summary}")
Task("Research: find best practices and analogues for {task_summary}")
// All three run concurrently
```

**After all return:** Collect results into a single research context document. Inject this into every implementer subagent's prompt alongside the task text. This ensures implementers conform to existing codebase patterns without having to discover them.

**When to skip:** If the plan has only 1 trivial step (e.g., rename a variable, fix a typo), skip research — the overhead is not justified.

## Phase 2: Dependency Analysis & Parallel Implementer Dispatch

After extracting all tasks from the plan, analyze them for dependencies before dispatching implementers. Independent tasks can run in parallel; dependent tasks must remain sequential.

### Dependency Analysis Rules

| Relationship | Verdict | Rationale |
|---|---|---|
| Steps modify DIFFERENT files | Independent — parallel OK | No file-level conflicts possible |
| Steps modify the SAME file | Dependent — sequential | Concurrent edits to same file cause merge conflicts |
| Step B imports/uses output of Step A | Dependent — sequential | Step B cannot compile/test without Step A's artifacts |
| Step B references types/interfaces defined by Step A | Dependent — sequential | Type definitions must exist before use |
| Unclear relationship | Dependent — sequential | When in doubt, sequential is safer |

### Example Dependency Graph

```yaml
# Plan steps:
step_1: "Add rating field to Ticket model"           # touches: models/ticket.py
step_2: "Add FSM transition for rating state"         # touches: fsm/transitions.py
step_3: "Add callback handler for rating"             # touches: handlers/rating.py — imports from step_1, step_2
step_4: "Add admin panel display for ratings"         # touches: admin/views.py — imports from step_1

# Dependency analysis:
# step_1 and step_2: DIFFERENT files, no import relationship → INDEPENDENT
# step_3: imports from step_1 AND step_2 → DEPENDENT on both
# step_4: imports from step_1 → DEPENDENT on step_1

# Dispatch schedule:
# Wave 1 (parallel):  [Implementer A: step_1] [Implementer B: step_2]
# Wave 2 (after wave 1): [Implementer C: step_3] [Implementer D: step_4]
#   (step_4 only needs step_1, but wave granularity keeps it simple)
```

### Dispatch Rules

1. Group plan steps into waves based on dependency analysis
2. Within a wave, dispatch all implementers in parallel
3. Wait for ALL implementers in a wave to complete (and pass review) before starting the next wave
4. Each implementer in a parallel wave gets the research context + its own task text + awareness of what other parallel implementers are doing (to avoid accidental overlap)

**Fallback:** If all steps are dependent (linear chain), dispatch them sequentially — one at a time. This is the same behavior as the original pipeline. Parallel dispatch is an optimization, not a requirement.

## Phase 3: Parallel Reviewers

After each implementer completes, dispatch BOTH reviewers simultaneously — spec-reviewer and code-quality-reviewer run in parallel, not sequentially.

### Why Parallel Reviewers

The two reviewers check orthogonal concerns:
- **Spec reviewer:** "Does it match the spec?" (functional correctness)
- **Quality reviewer:** "Is it well-built?" (code quality, patterns, maintainability)

These concerns are independent — one reviewer does not need the other's output. Running them in parallel cuts review wall-clock time in half.

### Dispatch

```
// After implementer completes:
Task("Spec review: {task} using ./spec-reviewer-prompt.md")
Task("Quality review: {task} using ./code-quality-reviewer-prompt.md")
// Both run concurrently
```

### Decision Matrix

| Spec Review | Quality Review | Action |
|---|---|---|
| Approve | Approve | Next step (or next wave) |
| Reject | Approve | Implementer fixes spec issues → BOTH re-review |
| Approve | Reject | Implementer fixes quality issues → BOTH re-review |
| Reject | Reject | Implementer fixes ALL issues → BOTH re-review |

### Why BOTH Must Re-Review After Any Rejection

A spec fix might introduce a quality regression (e.g., adding missing functionality with duplicated code). A quality fix might break spec compliance (e.g., refactoring that changes behavior). Fresh review of both dimensions after any change ensures nothing slips through.

This is non-negotiable: after ANY rejection, the implementer fixes the issues, and BOTH reviewers re-review from scratch. Never skip the second reviewer just because only one rejected.

## Model Selection

Use Opus for ALL subagents — implementers, reviewers, and research agents alike. This is a hard requirement.

**Why:** Quality and consistency across the pipeline matter more than marginal cost savings. Cheaper models produce lower-quality implementations that require more review iterations, ultimately costing more in total. Opus ensures first-pass quality is high, reducing the fix-review loop count.

**Applies to:**
- Research agents (Phase 1)
- Implementer subagents (Phase 3)
- Spec reviewer subagents (Phase 3)
- Code quality reviewer subagents (Phase 3)
- Final code reviewer subagent

## Handling Implementer Status

Implementer subagents report one of four statuses. Handle each appropriately:

**DONE:** Proceed to parallel review (dispatch both reviewers simultaneously).

**DONE_WITH_CONCERNS:** The implementer completed the work but flagged doubts. Read the concerns before proceeding. If the concerns are about correctness or scope, address them before review. If they're observations (e.g., "this file is getting large"), note them and proceed to review.

**NEEDS_CONTEXT:** The implementer needs information that wasn't provided. Provide the missing context and re-dispatch.

**BLOCKED:** The implementer cannot complete the task. Assess the blocker:
1. If it's a context problem, provide more context and re-dispatch
2. If the task is too large, break it into smaller pieces
3. If the plan itself is wrong, escalate to the human

**Never** ignore an escalation or force the same subagent to retry without changes. If the implementer said it's stuck, something needs to change.

## Prompt Templates

- `./implementer-prompt.md` - Dispatch implementer subagent
- `./spec-reviewer-prompt.md` - Dispatch spec compliance reviewer subagent
- `./code-quality-reviewer-prompt.md` - Dispatch code quality reviewer subagent

## Example Workflow

```
You: I'm using Subagent-Driven Development to execute this plan.

=== Phase 1: Parallel Research ===

[Dispatch 3 research agents in parallel]
  Research Agent 1: "Found existing pattern: models use SQLAlchemy declarative base,
    all in src/models/. Naming convention: snake_case classes."
  Research Agent 2: "Integration points: Ticket model used by FSM engine (fsm/engine.py),
    handlers (handlers/*.py), admin panel (admin/views.py). No shared mutable state."
  Research Agent 3: "Project conventions: all new fields need Alembic migration,
    tests use pytest fixtures from conftest.py, ADR-0012 requires type hints."

[Collect research into context document]

=== Phase 2: Plan Analysis ===

[Read plan file once: docs/superpowers/plans/feature-plan.md]
[Extract all 4 tasks with full text and context]
[Analyze dependencies:]
  step_1 (models/ticket.py) and step_2 (fsm/transitions.py) → INDEPENDENT
  step_3 (handlers/rating.py) → depends on step_1, step_2
  step_4 (admin/views.py) → depends on step_1
[Create TodoWrite with all tasks]

=== Phase 3: Implementation ===

--- Wave 1 (parallel): step_1 + step_2 ---

[Dispatch Implementer A: step_1 with research context]
[Dispatch Implementer B: step_2 with research context]
// Both run concurrently

Implementer A: "Before I begin - should rating be nullable or have a default?"
You: "Nullable, default None — not all tickets get rated."
Implementer A: "Got it. Implementing..."
[Later] Implementer A:
  - Added rating field to Ticket model
  - Created Alembic migration
  - Tests: 3/3 passing
  - Committed

Implementer B: [No questions, proceeds]
  - Added RATED state and transition
  - Tests: 4/4 passing
  - Committed

[Dispatch parallel reviewers for step_1]
  Spec reviewer: ✅ Spec compliant
  Quality reviewer: ✅ Clean, follows project conventions
[Mark step_1 complete]

[Dispatch parallel reviewers for step_2]
  Spec reviewer: ✅ Spec compliant
  Quality reviewer: ❌ Issue: transition guard missing type hint (ADR-0012)

[Implementer B fixes type hint]
[Re-dispatch BOTH reviewers for step_2]
  Spec reviewer: ✅ Still compliant
  Quality reviewer: ✅ Approved
[Mark step_2 complete]

--- Wave 2 (parallel): step_3 + step_4 ---

[Dispatch Implementer C: step_3 with research context]
[Dispatch Implementer D: step_4 with research context]
// Both run concurrently (step_4 only needs step_1 which is done)

Implementer C:
  - Added callback handler
  - Tests: 6/6 passing
  - Committed

Implementer D:
  - Added admin display
  - Tests: 2/2 passing
  - Committed

[Dispatch parallel reviewers for step_3]
  Spec reviewer: ❌ Missing: error message for invalid rating value
  Quality reviewer: ❌ Magic number 5 for max rating

[Implementer C fixes both issues]
[Re-dispatch BOTH reviewers for step_3]
  Spec reviewer: ✅ Now compliant
  Quality reviewer: ✅ Approved
[Mark step_3 complete]

[Dispatch parallel reviewers for step_4]
  Spec reviewer: ✅ Spec compliant
  Quality reviewer: ✅ Approved
[Mark step_4 complete]

=== Finalization ===

[Dispatch final code-reviewer for entire implementation]
Final reviewer: All requirements met, consistent patterns, ready to merge

Done!
```

## Advantages

**vs. Manual execution:**
- Subagents follow TDD naturally
- Fresh context per task (no confusion)
- Parallel-safe (subagents don't interfere)
- Subagent can ask questions (before AND during work)

**vs. Executing Plans:**
- Same session (no handoff)
- Continuous progress (no waiting)
- Review checkpoints automatic

**Efficiency gains:**
- Parallel research eliminates discovery overhead during implementation
- Parallel implementers for independent steps cut wall-clock time
- Parallel reviewers halve review duration per step
- Controller curates exactly what context is needed
- Subagent gets complete information upfront (research + task text)
- Questions surfaced before work begins (not after)

**Quality gates:**
- Research phase catches codebase conventions before implementation starts
- Self-review catches issues before handoff
- Parallel two-stage review: spec compliance AND code quality simultaneously
- Review loops ensure fixes actually work
- BOTH reviewers re-check after any fix (cross-concern safety)
- Spec compliance prevents over/under-building
- Code quality ensures implementation is well-built

**Cost:**
- More subagent invocations (research + implementer + 2 reviewers per task)
- Controller does more prep work (research, dependency analysis, extracting all tasks)
- Review loops add iterations
- But: parallel execution reduces wall-clock time; research reduces fix iterations; Opus first-pass quality reduces review loops

## Red Flags

**Never:**
- Start implementation on main/master branch without explicit user consent
- Skip reviews (spec compliance OR code quality)
- Proceed with unfixed issues
- Dispatch parallel implementers on DEPENDENT steps (use dependency analysis first)
- Skip the parallel research phase (unless the task is trivially simple)
- Make subagent read plan file (provide full text instead)
- Skip scene-setting context (subagent needs to understand where task fits)
- Ignore subagent questions (answer before letting them proceed)
- Accept "close enough" on spec compliance (spec reviewer found issues = not done)
- Skip review loops (reviewer found issues = implementer fixes = review again)
- Let implementer self-review replace actual review (both are needed)
- Skip re-review of EITHER reviewer after a fix (both must re-review, always)
- Move to next task while either review has open issues
- Use a model other than Opus for any subagent (research, implementation, or review)

**If subagent asks questions:**
- Answer clearly and completely
- Provide additional context if needed
- Don't rush them into implementation

**If either reviewer finds issues:**
- Implementer fixes ALL issues from BOTH reviewers
- BOTH reviewers re-review (not just the one that rejected)
- Repeat until both approve
- Don't skip the re-review for either reviewer

**If subagent fails task:**
- Dispatch fix subagent with specific instructions
- Don't try to fix manually (context pollution)

**Parallel implementer safety:**
- Always run dependency analysis before dispatching parallel implementers
- When in doubt about independence, dispatch sequentially
- Each parallel implementer must be told what the other parallel implementers are doing
- Never dispatch parallel implementers that touch the same file

## Integration

**Required workflow skills:**
- **superpowers:using-git-worktrees** - REQUIRED: Set up isolated workspace before starting
- **superpowers:writing-plans** - Creates the plan this skill executes
- **superpowers:requesting-code-review** - Code review template for reviewer subagents
- **superpowers:dispatching-parallel-agents** - Pattern for parallel subagent dispatch
- **superpowers:finishing-a-development-branch** - Complete development after all tasks

**Subagents should use:**
- **superpowers:test-driven-development** - Subagents follow TDD for each task

**Alternative workflow:**
- **superpowers:executing-plans** - Use for parallel session instead of same-session execution
