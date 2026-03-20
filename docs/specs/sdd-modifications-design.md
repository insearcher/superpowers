# SDD Pipeline Modifications — Design Spec

## Overview

Modifications to the standard Superpowers SDD pipeline to support:
1. Pre-brainstorm intake interview (context-aware design depth)
2. Confidence-based iteration (replacing 3-iteration hard cap)
3. Parallel subagent dispatch (research, implementation, review)
4. Codex cross-agent review gate

These changes are implemented as skill overrides in the forked superpowers repo.
Upstream updates from `obra/superpowers` can be merged into skills that are NOT modified.

## Modified Skills

| Skill | Change Type | Summary |
|-------|------------|---------|
| `brainstorming` | Modified | Add intake phase + confidence threshold |
| `subagent-driven-development` | Modified | Parallel implementers + parallel reviewers |
| `writing-plans` | Modified | Codex review gate after plan approval |
| `intake-interview` | **New** | Pre-brainstorm context gathering |

Unmodified skills track upstream as-is.

---

## 1. Intake Interview (New Skill)

### Purpose

Gather project context BEFORE brainstorming to calibrate design depth.
Prevents over-engineering on MVP tasks and under-engineering on production tasks.

### Trigger

Invoked automatically at the start of brainstorming, before any design work.

### Questions (5-7, adaptive)

1. **Business goal:** "Зачем эта задача? Какую проблему решает?"
2. **Depth:** "Это MVP/прототип или production-grade?"
3. **Backward compatibility:** "Нужна ли обратная совместимость с существующим API/данными?"
4. **Deadline:** "Какой дедлайн? Горит или relaxed?"
5. **Users:** "Кто будет пользоваться? Конечные пользователи или внутренняя команда?"
6. **Dependencies:** "Есть ли блокеры или зависимости от других задач?"
7. **Scope guard:** "Что точно НЕ нужно делать в этой задаче?"

### Output: Design Context Document

```yaml
design_context:
  depth: mvp | standard | production
  backward_compat: required | optional | none
  deadline: relaxed | normal | tight
  target_users: end_users | internal | developers
  scope_guard:
    - "без аналитики"
    - "только новые записи"
  dependencies: []
  priority: p0 | p1 | p2
```

### How Design Context Affects Downstream

| Aspect | MVP | Standard | Production |
|--------|-----|----------|------------|
| Corner cases | Skip | Document, don't implement | Implement |
| Error handling | Basic (log + generic error) | User-facing messages | Full recovery, retry, monitoring |
| Backward compat | None unless explicit | Migration path | Full backward compat + deprecation |
| Test coverage | Happy path + 1 edge case | Happy path + edge cases + error paths | Full coverage + property tests |
| Documentation | Inline comments only | Design doc | Design doc + ADR + API docs |
| Performance | "Good enough" | Benchmarked | Load tested + optimized |

---

## 2. Brainstorming with Confidence Threshold

### Current Behavior (upstream)

- Spec-document-reviewer subagent checks spec
- Max 3 review iterations, then escalate to human
- Hard cap regardless of spec quality

### New Behavior

Replace 3-iteration cap with **confidence scoring system**.

### Confidence Dimensions (5 axes, 0-100 each)

1. **Requirements coverage** — Are all requirements from the intake addressed?
2. **Contract clarity** — Are data types, APIs, and interfaces unambiguous?
3. **Testability** — Can every requirement be verified with an automated test?
4. **Ambiguity** — Are there open questions or undefined behaviors?
5. **Depth fit** — Does design complexity match the `depth` from intake?

### Scoring Rules

After each review iteration, the reviewer scores all 5 dimensions.

```
overall_confidence = min(requirements, contracts, testability, 100 - ambiguity, depth_fit)
```

Using `min` (not average) because one weak dimension blocks the whole spec.

### Thresholds (configurable per priority)

| Priority | Required Confidence | Rationale |
|----------|-------------------|-----------|
| p0 (urgent) | 95% | Critical path, no room for ambiguity |
| p1 (high) | 90% | Important but recoverable |
| p2 (normal) | 80% | Good enough for MVP/standard work |

### Iteration Rules

- Continue iterating while `overall_confidence < threshold`
- **Escalate to human** only if confidence does not increase for 2 consecutive iterations (plateau)
- No hard cap on iterations (but plateau detection prevents infinite loops)
- Each iteration: reviewer provides specific feedback → author fixes → reviewer re-scores

### Example Flow

```
Iteration 1: req=70 contracts=60 test=80 ambiguity=30 depth=90
  → overall = min(70, 60, 80, 70, 90) = 60% < 80% → continue
  → feedback: "contracts unclear for rating storage"

Iteration 2: req=85 contracts=85 test=85 ambiguity=15 depth=90
  → overall = min(85, 85, 85, 85, 90) = 85% ≥ 80% → APPROVED (p2)

(If p0: would continue to 95%)
```

---

## 3. Parallel Subagent Dispatch

### Current Behavior (upstream)

Sequential per task:
```
implementer → spec-reviewer → quality-reviewer → next task
```

### New Behavior

Three levels of parallelism:

### 3a. Parallel Research Agents (before brainstorm)

After intake, before brainstorm starts:

```
┌─ Research Agent 1: Find existing patterns in codebase
├─ Research Agent 2: Analyze dependencies and integration points
└─ Research Agent 3: Search for best practices / analogues
```

All results collected and injected into brainstorm context.

### 3b. Parallel Implementers (independent plan steps)

Plan steps are analyzed for dependencies:

```yaml
# Example plan dependency graph:
step_1: "Add rating field to Ticket model"     # independent
step_2: "Add FSM transition for rating"         # independent
step_3: "Add callback handler"                  # depends on step_1, step_2
step_4: "Add admin panel display"               # depends on step_1
```

Dispatch:
```
Time 0:  [Implementer A: step_1] [Implementer B: step_2]  ← parallel
Time 1:  [Implementer C: step_3] [Implementer D: step_4]  ← after deps complete
```

### Dependency Analysis Rules

- Steps modifying DIFFERENT files → independent (parallel OK)
- Steps modifying SAME file → dependent (sequential)
- Steps where one imports/uses output of another → dependent
- When in doubt → sequential (safer)

### 3c. Parallel Reviewers (per completed step)

After each implementer completes:

```
┌─ Spec Compliance Reviewer    ← "Does it match the spec?"
└─ Code Quality Reviewer       ← "Is it well-built?"
```

Both run simultaneously. Decision matrix:

| Spec Review | Quality Review | Action |
|-------------|---------------|--------|
| Approve | Approve | Next step |
| Reject | Approve | Implementer fixes spec issues, BOTH re-review |
| Approve | Reject | Implementer fixes quality issues, BOTH re-review |
| Reject | Reject | Implementer fixes all issues, BOTH re-review |

### Why BOTH re-review after any rejection

A spec fix might introduce a quality issue and vice versa.
Fresh review of both after any change ensures nothing slips.

---

## 4. Codex Cross-Agent Review Gate

### Position in Pipeline

```
brainstorm → spec written → subagent spec-review → CODEX REVIEW → write-plan
                                                         ↑
write-plan → plan written → subagent plan-review → CODEX REVIEW → implementation
```

Codex reviews AFTER subagent review (subagent catches obvious issues first,
Codex provides architectural/strategic review).

### Codex Review Invocation

Via MCP (Codex running as MCP server on same VPS):

```
Claude Code → MCP call → codex mcp-server → review → structured response
```

### Codex Review Prompt Template

```markdown
You are reviewing a {document_type} for task {issue_id}.

## Design Context
{design_context_yaml}

## Document
{spec_or_plan_content}

## Project Context
{agents_md_content}

## Review Criteria
1. Does the design depth match the context? (depth: {depth})
   - For MVP: flag any over-engineering (unnecessary abstractions, corner cases, backward compat)
   - For production: flag any under-engineering (missing error handling, edge cases)
2. Is the architecture consistent with existing patterns in AGENTS.md?
3. Are there any risks or blind spots the author missed?
4. Is the scope appropriate? (check against scope_guard)

## Output Format
- verdict: approve | reject
- confidence: 0-100
- findings: [{severity, description, suggestion}]
- summary: one paragraph
```

### Handling Codex Feedback

- **approve** → proceed to next phase
- **reject** → Claude fixes based on findings → re-submit to Codex
- **Max 2 Codex iterations** (Codex review is strategic, not iterative refinement)
- If still rejected after 2 iterations → escalate to operator

---

## Upstream Merge Strategy

### Branch Structure

```
main          ← upstream tracking (merge from obra/superpowers)
custom        ← our modifications (default branch)
```

### Merge Process

```bash
git fetch upstream
git checkout main
git merge upstream/main
git checkout custom
git merge main  # resolve conflicts in modified skills only
```

### Conflict Zones

Only 3 files will have conflicts on upstream merge:
- `skills/brainstorming/SKILL.md`
- `skills/subagent-driven-development/SKILL.md`
- `skills/writing-plans/SKILL.md`

New skill `skills/intake-interview/` will never conflict (doesn't exist upstream).

### Breaking Change Detection

Before merging upstream:
1. Read upstream CHANGELOG.md
2. Check if modified skills have structural changes (new sections, renamed phases)
3. If structural change → manual merge with careful review
4. If only content additions → auto-merge likely safe
