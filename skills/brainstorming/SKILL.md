---
name: brainstorming
description: "You MUST use this before any creative work - creating features, building components, adding functionality, or modifying behavior. Explores user intent, requirements and design before implementation."
---

# Brainstorming Ideas Into Designs

Help turn ideas into fully formed designs and specs through natural collaborative dialogue.

Start by understanding the current project context, then ask questions one at a time to refine the idea. Once you understand what you're building, present the design and get user approval.

<HARD-GATE>
Do NOT invoke any implementation skill, write any code, scaffold any project, or take any implementation action until you have presented a design and the user has approved it. This applies to EVERY project regardless of perceived simplicity.
</HARD-GATE>

## Anti-Pattern: "This Is Too Simple To Need A Design"

Every project goes through this process. A todo list, a single-function utility, a config change — all of them. "Simple" projects are where unexamined assumptions cause the most wasted work. The design can be short (a few sentences for truly simple projects), but you MUST present it and get approval.

## Checklist

You MUST create a task for each of these items and complete them in order:

1. **Intake interview** — invoke the intake-interview skill to gather Design Context (depth, priority, scope guard) BEFORE any design work
2. **Explore project context** — check files, docs, recent commits
3. **Offer visual companion** (if topic will involve visual questions) — this is its own message, not combined with a clarifying question. See the Visual Companion section below.
4. **Ask clarifying questions** — one at a time, understand purpose/constraints/success criteria
5. **Propose 2-3 approaches** — with trade-offs and your recommendation
6. **Present design** — in sections scaled to their complexity, calibrated to Design Context depth (see Design Context Depth Calibration below), get user approval after each section
7. **Write design doc** — save to `docs/superpowers/specs/YYYY-MM-DD-<topic>-design.md` and commit
8. **Spec review loop** — dispatch spec-document-reviewer subagent with precisely crafted review context (never your session history); fix issues and re-dispatch until confidence threshold met (see Confidence Scoring below)
9. **User reviews written spec** — ask user to review the spec file before proceeding
10. **Transition to implementation** — invoke writing-plans skill to create implementation plan

## Process Flow

```dot
digraph brainstorming {
    "Invoke intake-interview" [shape=box];
    "Explore project context" [shape=box];
    "Visual questions ahead?" [shape=diamond];
    "Offer Visual Companion\n(own message, no other content)" [shape=box];
    "Ask clarifying questions" [shape=box];
    "Propose 2-3 approaches" [shape=box];
    "Present design sections" [shape=box];
    "User approves design?" [shape=diamond];
    "Write design doc" [shape=box];
    "Spec review loop\n(confidence scoring)" [shape=box];
    "Confidence ≥ threshold?" [shape=diamond];
    "Plateau detected?\n(no increase for 2 iterations)" [shape=diamond];
    "Escalate to human" [shape=box];
    "User reviews spec?" [shape=diamond];
    "Invoke writing-plans skill" [shape=doublecircle];

    "Invoke intake-interview" -> "Explore project context";
    "Explore project context" -> "Visual questions ahead?";
    "Visual questions ahead?" -> "Offer Visual Companion\n(own message, no other content)" [label="yes"];
    "Visual questions ahead?" -> "Ask clarifying questions" [label="no"];
    "Offer Visual Companion\n(own message, no other content)" -> "Ask clarifying questions";
    "Ask clarifying questions" -> "Propose 2-3 approaches";
    "Propose 2-3 approaches" -> "Present design sections";
    "Present design sections" -> "User approves design?";
    "User approves design?" -> "Present design sections" [label="no, revise"];
    "User approves design?" -> "Write design doc" [label="yes"];
    "Write design doc" -> "Spec review loop\n(confidence scoring)";
    "Spec review loop\n(confidence scoring)" -> "Confidence ≥ threshold?";
    "Confidence ≥ threshold?" -> "User reviews spec?" [label="yes"];
    "Confidence ≥ threshold?" -> "Plateau detected?\n(no increase for 2 iterations)" [label="no"];
    "Plateau detected?\n(no increase for 2 iterations)" -> "Escalate to human" [label="yes"];
    "Plateau detected?\n(no increase for 2 iterations)" -> "Spec review loop\n(confidence scoring)" [label="no, fix and\nre-dispatch"];
    "Escalate to human" -> "Spec review loop\n(confidence scoring)" [label="human provides\nguidance"];
    "User reviews spec?" -> "Write design doc" [label="changes requested"];
    "User reviews spec?" -> "Invoke writing-plans skill" [label="approved"];
}
```

**The terminal state is invoking writing-plans.** Do NOT invoke frontend-design, mcp-builder, or any other implementation skill. The ONLY skill you invoke after brainstorming is writing-plans.

## The Process

**Understanding the idea:**

- Check out the current project state first (files, docs, recent commits)
- Before asking detailed questions, assess scope: if the request describes multiple independent subsystems (e.g., "build a platform with chat, file storage, billing, and analytics"), flag this immediately. Don't spend questions refining details of a project that needs to be decomposed first.
- If the project is too large for a single spec, help the user decompose into sub-projects: what are the independent pieces, how do they relate, what order should they be built? Then brainstorm the first sub-project through the normal design flow. Each sub-project gets its own spec → plan → implementation cycle.
- For appropriately-scoped projects, ask questions one at a time to refine the idea
- Prefer multiple choice questions when possible, but open-ended is fine too
- Only one question per message - if a topic needs more exploration, break it into multiple questions
- Focus on understanding: purpose, constraints, success criteria

**Exploring approaches:**

- Propose 2-3 different approaches with trade-offs
- Present options conversationally with your recommendation and reasoning
- Lead with your recommended option and explain why

**Presenting the design:**

- Once you believe you understand what you're building, present the design
- Scale each section to its complexity: a few sentences if straightforward, up to 200-300 words if nuanced
- Ask after each section whether it looks right so far
- Cover: architecture, components, data flow, error handling, testing
- Be ready to go back and clarify if something doesn't make sense

**Design for isolation and clarity:**

- Break the system into smaller units that each have one clear purpose, communicate through well-defined interfaces, and can be understood and tested independently
- For each unit, you should be able to answer: what does it do, how do you use it, and what does it depend on?
- Can someone understand what a unit does without reading its internals? Can you change the internals without breaking consumers? If not, the boundaries need work.
- Smaller, well-bounded units are also easier for you to work with - you reason better about code you can hold in context at once, and your edits are more reliable when files are focused. When a file grows large, that's often a signal that it's doing too much.

**Working in existing codebases:**

- Explore the current structure before proposing changes. Follow existing patterns.
- Where existing code has problems that affect the work (e.g., a file that's grown too large, unclear boundaries, tangled responsibilities), include targeted improvements as part of the design - the way a good developer improves code they're working in.
- Don't propose unrelated refactoring. Stay focused on what serves the current goal.

## After the Design

**Documentation:**

- Write the validated design (spec) to `docs/superpowers/specs/YYYY-MM-DD-<topic>-design.md`
  - (User preferences for spec location override this default)
- Use elements-of-style:writing-clearly-and-concisely skill if available
- Commit the design document to git

**Spec Review Loop (Confidence-Based):**
After writing the spec document:

1. Dispatch spec-document-reviewer subagent (see spec-document-reviewer-prompt.md) with Design Context from intake
2. Reviewer scores spec on 5 confidence dimensions (see Confidence Scoring below)
3. If confidence < threshold: fix issues, re-dispatch, reviewer re-scores
4. If confidence plateaus (no increase for 2 consecutive iterations): escalate to human
5. No hard cap on iterations — continue until threshold met or plateau detected

**User Review Gate:**
After the spec review loop passes, ask the user to review the written spec before proceeding:

> "Spec written and committed to `<path>`. Please review it and let me know if you want to make any changes before we start writing out the implementation plan."

Wait for the user's response. If they request changes, make them and re-run the spec review loop. Only proceed once the user approves.

**Implementation:**

- Invoke the writing-plans skill to create a detailed implementation plan
- Do NOT invoke any other skill. writing-plans is the next step.

## Design Context Depth Calibration

The intake-interview skill produces a Design Context document with a `depth` field (mvp, standard, production). Use this to calibrate the design:

| Aspect | MVP | Standard | Production |
|--------|-----|----------|------------|
| Corner cases | Skip | Document, don't implement | Implement |
| Error handling | Basic (log + generic error) | User-facing messages | Full recovery, retry, monitoring |
| Backward compat | None unless explicit | Migration path | Full backward compat + deprecation |
| Test coverage | Happy path + 1 edge case | Happy path + edge cases + error paths | Full coverage + property tests |
| Documentation | Inline comments only | Design doc | Design doc + ADR + API docs |
| Performance | "Good enough" | Benchmarked | Load tested + optimized |

When presenting design sections, match this depth. For MVP: actively strip out corner cases, skip backward compatibility unless the user explicitly asked for it, keep error handling simple. For Production: flag anything missing from the table above.

## Confidence Scoring

Replaces the fixed iteration cap. After each spec review iteration, the reviewer scores the spec on 5 dimensions.

### Dimensions (0-100 each)

| # | Dimension | What it measures |
|---|-----------|-----------------|
| 1 | **Requirements coverage** | Are all requirements from the intake addressed? |
| 2 | **Contract clarity** | Are data types, APIs, and interfaces unambiguous? |
| 3 | **Testability** | Can every requirement be verified with an automated test? |
| 4 | **Ambiguity** (inverted) | Are there open questions or undefined behaviors? Score 0 = fully ambiguous, 100 = no ambiguity |
| 5 | **Depth fit** | Does design complexity match the `depth` from intake? |

### Scoring Formula

```
overall_confidence = min(requirements, contracts, testability, ambiguity, depth_fit)
```

Using `min` (not average) because one weak dimension blocks the whole spec.

### Thresholds (by priority from intake)

| Priority | Required Confidence | Rationale |
|----------|-------------------|-----------|
| p0 (urgent) | 95% | Critical path, no room for ambiguity |
| p1 (high) | 90% | Important but recoverable |
| p2 (normal) | 80% | Good enough for MVP/standard work |

### Iteration Rules

- Continue iterating while `overall_confidence < threshold`
- **Escalate to human** only if confidence does not increase for 2 consecutive iterations (plateau detection)
- No hard cap on iterations (plateau detection prevents infinite loops)
- Each iteration: reviewer provides specific feedback with dimension scores, author fixes, reviewer re-scores

### Reviewer Score Report Format

After each review iteration, the reviewer must produce a score report:

```
## Confidence Score — Iteration N

| Dimension             | Score | Notes                              |
|-----------------------|-------|------------------------------------|
| Requirements coverage |  85   | Missing error path for X           |
| Contract clarity      |  90   | All APIs well-defined              |
| Testability           |  80   | Y scenario hard to verify          |
| Ambiguity             |  70   | Open question: how to handle Z?    |
| Depth fit             |  95   | Matches standard depth             |

**Overall: 70** (min of all dimensions)
**Threshold: 80** (p2)
**Verdict: CONTINUE** — ambiguity dimension below threshold

Specific feedback:
1. Resolve open question about Z handling
2. Add test scenario for Y
```

### Example Flow

```
Iteration 1: req=70 contracts=60 test=80 ambiguity=70 depth=90
  → overall = min(70, 60, 80, 70, 90) = 60% < 80% → CONTINUE
  → feedback: "contracts unclear for rating storage"

Iteration 2: req=85 contracts=85 test=85 ambiguity=85 depth=90
  → overall = min(85, 85, 85, 85, 90) = 85% ≥ 80% → APPROVED (p2)

(If p0: would continue iterating to reach 95%)
```

### Plateau Detection

Track `overall_confidence` across iterations. If it does not increase for 2 consecutive iterations, the review loop is stuck — escalate to human with the current scores and unresolved feedback.

```
Iteration 3: overall = 75
Iteration 4: overall = 75  ← no increase
Iteration 5: overall = 75  ← plateau confirmed (2 consecutive), ESCALATE
```

## Key Principles

- **One question at a time** - Don't overwhelm with multiple questions
- **Multiple choice preferred** - Easier to answer than open-ended when possible
- **YAGNI ruthlessly** - Remove unnecessary features from all designs
- **Explore alternatives** - Always propose 2-3 approaches before settling
- **Incremental validation** - Present design, get approval before moving on
- **Be flexible** - Go back and clarify when something doesn't make sense

## Visual Companion

A browser-based companion for showing mockups, diagrams, and visual options during brainstorming. Available as a tool — not a mode. Accepting the companion means it's available for questions that benefit from visual treatment; it does NOT mean every question goes through the browser.

**Offering the companion:** When you anticipate that upcoming questions will involve visual content (mockups, layouts, diagrams), offer it once for consent:
> "Some of what we're working on might be easier to explain if I can show it to you in a web browser. I can put together mockups, diagrams, comparisons, and other visuals as we go. This feature is still new and can be token-intensive. Want to try it? (Requires opening a local URL)"

**This offer MUST be its own message.** Do not combine it with clarifying questions, context summaries, or any other content. The message should contain ONLY the offer above and nothing else. Wait for the user's response before continuing. If they decline, proceed with text-only brainstorming.

**Per-question decision:** Even after the user accepts, decide FOR EACH QUESTION whether to use the browser or the terminal. The test: **would the user understand this better by seeing it than reading it?**

- **Use the browser** for content that IS visual — mockups, wireframes, layout comparisons, architecture diagrams, side-by-side visual designs
- **Use the terminal** for content that is text — requirements questions, conceptual choices, tradeoff lists, A/B/C/D text options, scope decisions

A question about a UI topic is not automatically a visual question. "What does personality mean in this context?" is a conceptual question — use the terminal. "Which wizard layout works better?" is a visual question — use the browser.

If they agree to the companion, read the detailed guide before proceeding:
`skills/brainstorming/visual-companion.md`
