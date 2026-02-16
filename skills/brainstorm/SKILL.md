---
name: brainstorm
description: "Structured think-before-you-code analysis. Produces a requirements breakdown, edge case inventory, tradeoffs matrix, and architecture impact assessment before any code is written."
---

| Property | Value |
|----------|-------|
| **name** | brainstorm |
| **description** | Structured think-before-you-code analysis. Produces a requirements breakdown, edge case inventory, tradeoffs matrix, and architecture impact assessment before any code is written. |
| **argument-hint** | `<description of the task or feature>` |
| **disable-model-invocation** | true |
| **allowed-tools** | Bash, Read, Glob, Grep, AskUserQuestion |

# Brainstorm

Enforce a thorough thinking phase before any code is written. Analyze the task from multiple angles and produce a structured analysis document the developer can review, challenge, and refine before implementation begins.

The user invokes this skill as `/brainstorm <description of the task>`. The task description is available as `$ARGUMENTS`.

## Workflow

### 1. Understand the Task

If `$ARGUMENTS` is empty, ask the user via `AskUserQuestion`:
> "What task or feature do you want to brainstorm?"

Read the task description and identify:
- What is being asked (the goal)
- What domain it touches (API, data layer, UI, infra, etc.)
- Whether it's a new feature, a change to existing behavior, or a bug fix

### 2. Explore the Codebase

Before analyzing anything, understand the current state of the code that would be affected.

1. Identify the areas of the codebase related to the task using Glob and Grep
2. Read the key files that would be touched or affected
3. Look for existing patterns, abstractions, and conventions in the relevant area
4. Check for related tests, configs, and documentation

Do NOT skip this step. The analysis must be grounded in the actual codebase, not generic advice.

### 3. Requirements Breakdown

Break the task into concrete requirements. For each requirement:

```
### R1: <Short title>

**What:** <One sentence describing what needs to happen>
**Why:** <Why this is needed — the user value or technical necessity>
**Acceptance criteria:**
- [ ] <Specific, testable condition>
- [ ] <Specific, testable condition>
```

Categorize requirements as:
- **Must have** — task fails without these
- **Should have** — expected but can be deferred
- **Nice to have** — improvements beyond the core ask

### 4. Edge Cases and Failure Modes

Inventory edge cases and failure scenarios. For each:

```
| # | Edge Case | Likelihood | Impact | Mitigation |
|---|-----------|------------|--------|------------|
| 1 | <description> | Low/Med/High | Low/Med/High | <how to handle> |
```

Think about:
- Null/empty/missing inputs
- Concurrent access or race conditions
- Partial failures (network, disk, downstream services)
- Boundary values (max size, zero, negative)
- Authorization and permissions edge cases
- Backward compatibility with existing data or API consumers
- What happens if this feature is half-deployed (rolling deployment)

### 5. Tradeoffs Matrix

Identify the key design decisions and present alternatives with tradeoffs.

For each decision point:

```
### Decision: <What needs to be decided>

| Option | Pros | Cons | Effort |
|--------|------|------|--------|
| A: <approach> | <benefits> | <drawbacks> | Low/Med/High |
| B: <approach> | <benefits> | <drawbacks> | Low/Med/High |

**Recommendation:** Option <X> because <reasoning>.
```

Common decision points to consider:
- Where to put the logic (which layer, which service)
- Data storage approach (new table, extend existing, cache)
- API design (new endpoint vs. extending existing)
- Sync vs. async processing
- Error handling strategy (fail fast, retry, fallback)
- Testing approach (unit, integration, both)

### 6. Architecture Impact

Assess how this change affects the broader system.

```
### Files to Modify
- `path/to/file.cs` — <what changes and why>
- `path/to/file.cs` — <what changes and why>

### Files to Create
- `path/to/new/file.cs` — <purpose>

### Dependencies Affected
- <package or service> — <how it's affected>

### Risks
- <risk description> — <severity and mitigation>
```

Check for:
- Breaking changes to existing APIs or interfaces
- Impact on downstream consumers
- Database migration needs
- Configuration changes required
- CI/CD pipeline impacts
- Performance implications (new queries, increased memory, etc.)

### 7. Open Questions

List anything that is still ambiguous or needs human decision-making:

```
### Open Questions

1. **<Question>** — <Why it matters and what the options are>
2. **<Question>** — <Why it matters and what the options are>
```

These should be genuine unknowns that the developer needs to resolve, not padding.

### 8. Present the Analysis

Combine all sections into a single structured output:

```
## Brainstorm: <Task Title>

### Summary
<2-3 sentence overview of the task and its scope>

### Requirements
<from step 3>

### Edge Cases
<from step 4>

### Tradeoffs
<from step 5>

### Architecture Impact
<from step 6>

### Open Questions
<from step 7>

### Suggested Next Steps
1. Resolve open questions
2. Use `/write-plan` to create a detailed implementation plan
3. Use `/start-work` to create a branch and begin implementation
```

After presenting the analysis, ask the user via `AskUserQuestion`:
> "Want to dig deeper into any section, or are you ready to move forward?"
> - Refine a section — I'll point out what to revisit
> - Move to planning — I'll use `/write-plan` next
> - Done — this is enough to start coding

If the user wants to refine, iterate on the specific section they point out.

## Important Rules

1. **No code** — this skill produces analysis only. Do not write, edit, or suggest code snippets.
2. **Ground in the codebase** — every observation must reference actual files, patterns, or conventions found in the repo. No generic advice.
3. **Be honest about unknowns** — if something is ambiguous, say so in Open Questions. Do not fabricate certainty.
4. **Keep it actionable** — every section should help the developer make a decision or avoid a mistake.
5. **Respect scope** — analyze what was asked, not the entire system. Stay focused on the task.

## Notes

- This skill pairs well with `/write-plan` — brainstorm first for analysis, then write-plan for the implementation roadmap
- The analysis is output directly to the conversation, not saved to a file. If the user wants it saved, they can ask.
- For large tasks, the tradeoffs matrix is the most valuable section — spend extra effort there
- Edge cases should be specific to the task, not a generic checklist
