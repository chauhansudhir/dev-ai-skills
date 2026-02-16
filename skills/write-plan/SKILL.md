---
name: write-plan
description: "Generate a detailed implementation plan as a Markdown doc in /docs/plans/. Breaks work into phases with file-level tasks, dependencies, and acceptance criteria."
---

| Property | Value |
|----------|-------|
| **name** | write-plan |
| **description** | Generate a detailed implementation plan as a Markdown doc in /docs/plans/. Breaks work into phases with file-level tasks, dependencies, and acceptance criteria. |
| **argument-hint** | `<description of the task or feature>` |
| **disable-model-invocation** | true |
| **allowed-tools** | Bash, Read, Write, Edit, Glob, Grep, AskUserQuestion |

# Write Plan

Generate a structured implementation plan and save it as a Markdown document in `/docs/plans/`. The plan serves as a persistent roadmap that can be shared, reviewed, and tracked across sessions.

The user invokes this skill as `/write-plan <description of the task>`. The task description is available as `$ARGUMENTS`.

## Workflow

### 1. Understand the Task

If `$ARGUMENTS` is empty, ask the user via `AskUserQuestion`:
> "What task or feature do you want to plan?"

Read the task description. Determine:
- The goal and scope
- Whether a `/brainstorm` analysis was already done in this session (if so, build on that context rather than re-analyzing)

### 2. Explore the Codebase

Understand the current state of the code relevant to the task.

1. Use Glob and Grep to find files related to the task
2. Read the key source files, tests, and configs that will be affected
3. Identify existing patterns, naming conventions, and architectural layers
4. Check for existing plans in `docs/plans/` to understand the format and conventions already in use

If `docs/plans/` already has plan files, read 1-2 of them to match the existing style and level of detail.

### 3. Determine Plan Scope

Ask the user via `AskUserQuestion`:

> "How detailed should the plan be?"
> - **Detailed (Recommended)** — Full breakdown with phases, file-level tasks, and acceptance criteria
> - **Lightweight** — High-level phases and key decisions only
> - **Spike** — Just enough to timebox an investigation (for unknowns)

### 4. Build the Plan

#### 4a. Summary

Write a concise summary:
- What is being built or changed
- Why (the motivation or problem being solved)
- High-level approach in 2-3 sentences

#### 4b. Phases

Break the work into sequential phases. Each phase should be independently deliverable where possible (can be built, tested, and reviewed on its own).

For each phase:

```
## Phase N: <Title>

**Goal:** <What this phase accomplishes>
**Depends on:** <Previous phase or "None">

### Tasks

- [ ] **<File path>** — <What to do and why>
  - <Specific change 1>
  - <Specific change 2>
- [ ] **<File path>** — <What to do and why>
  - <Specific change 1>

### Acceptance Criteria

- [ ] <Testable condition that proves this phase is done>
- [ ] <Testable condition>

### Notes

- <Any caveats, risks, or decisions specific to this phase>
```

**Phase guidelines:**
- **Phase 1** should always be the smallest possible change that proves the approach works (walking skeleton)
- Each phase should take no more than a few focused work sessions
- Put risky or uncertain work early — fail fast
- Group related file changes together within a phase
- Tests belong in the same phase as the code they cover, not in a separate "add tests" phase

#### 4c. File Manifest

Create a consolidated list of all files that will be created or modified across all phases:

```
### Files to Create
| File | Phase | Purpose |
|------|-------|---------|
| `path/to/new/file.cs` | 1 | <why> |

### Files to Modify
| File | Phase | Change |
|------|-------|--------|
| `path/to/existing/file.cs` | 1 | <what changes> |

### Files to Delete (if any)
| File | Phase | Reason |
|------|-------|--------|
| `path/to/old/file.cs` | 2 | <why> |
```

#### 4d. Dependencies and Prerequisites

List anything that must be true before work begins:

- Packages to install
- Environment setup
- External service access needed
- Decisions that must be made first (link to Open Questions)

#### 4e. Open Questions

Anything still unresolved that could affect the plan:

```
### Open Questions

1. **<Question>** — Affects Phase <N>. Default assumption: <what we'll do if no answer>.
```

Every open question should state which phase it affects and what the default assumption is if it goes unresolved.

#### 4f. Testing Strategy

Describe how the work will be verified:

- Which test projects will have new tests
- What types of tests (unit, integration, E2E)
- Coverage expectations
- How to run the relevant tests

#### 4g. Rollback Plan

For non-trivial changes, describe how to revert if something goes wrong:

- Is the change behind a feature flag?
- Can it be reverted with a single git revert?
- Are there database migrations that need reverse scripts?
- What monitoring or alerts should be watched after deployment?

### 5. Generate the Plan File

#### File Naming

Generate a filename using the pattern:
```
docs/plans/YYYY-MM-DD-<kebab-case-title>.md
```

Use today's date and a concise title derived from the task description.

**Examples:**
- `docs/plans/2025-06-15-add-cosmosdb-support.md`
- `docs/plans/2025-06-15-fix-redis-cache-warmup.md`
- `docs/plans/2025-06-15-recommendation-post-endpoint.md`

#### Create the Directory

If `docs/plans/` does not exist, create it:

```bash
mkdir -p docs/plans
```

On Windows:
```bash
if not exist "docs\plans" mkdir "docs\plans"
```

#### Write the Plan

Write the full plan document using the Write tool. The document structure:

```markdown
# Plan: <Title>

**Date:** <YYYY-MM-DD>
**Author:** <git user alias>
**Status:** Draft

## Summary

<from step 4a>

## Phases

<from step 4b>

## File Manifest

<from step 4c>

## Dependencies and Prerequisites

<from step 4d>

## Open Questions

<from step 4e>

## Testing Strategy

<from step 4f>

## Rollback Plan

<from step 4g>
```

For **Lightweight** scope (step 3), include only: Summary, Phases (without file-level tasks), and Open Questions.

For **Spike** scope (step 3), include only: Summary, what you're investigating, timebox, and expected outputs.

### 6. Present the Plan

After writing the file, display the plan to the user and confirm:

> Plan saved to `docs/plans/<filename>.md`.

Then ask via `AskUserQuestion`:

> "How does the plan look?"
> - **Looks good** — ready to start implementation
> - **Needs changes** — I'll point out what to adjust
> - **Too detailed / not detailed enough** — adjust the level

If the user wants changes, edit the plan file with the requested adjustments and re-present.

## Important Rules

1. **Always save to a file** — the plan must persist in `docs/plans/`. It's not just conversation output.
2. **Ground in the codebase** — file paths, class names, and patterns must reflect the actual repo. No placeholder paths.
3. **Phases must be ordered** — dependencies between phases must be explicit. No circular dependencies.
4. **Tasks reference real files** — every task should name the specific file being created or modified.
5. **Acceptance criteria are testable** — not vague ("it works") but specific ("endpoint returns 200 with valid payload").
6. **Don't write code** — the plan describes what to do, not how to do it at the code level. No code snippets.
7. **Respect existing plans** — if `docs/plans/` has existing documents, match their style and format.

## Notes

- This skill pairs well with `/brainstorm` — brainstorm first for analysis, then write-plan for the roadmap
- Plans are Markdown files, easily reviewable in PRs and readable in any editor
- The plan status field (`Draft`, `In Progress`, `Complete`, `Abandoned`) can be updated manually as work progresses
- For very large features, consider one plan per major phase rather than one massive document
- The file manifest is the most actionable section — reviewers can quickly see the blast radius
- Use `/start-work` after the plan is approved to create a branch and begin implementation
