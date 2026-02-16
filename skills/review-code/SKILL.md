---
name: review-code
description: "Multi-model code review of local changes. Get parallel reviews from multiple AI models via GitHub Copilot CLI, then synthesize into unified actionable feedback with agreements, disagreements, and prioritized suggestions."
---

| Property | Value |
|----------|-------|
| **name** | review-code |
| **description** | Multi-model code review of local changes. Get parallel reviews from multiple AI models via GitHub Copilot CLI, then synthesize into unified actionable feedback with agreements, disagreements, and prioritized suggestions. |
| **argument-hint** | `[--staged \| --uncommitted \| --branch]` |
| **disable-model-invocation** | true |
| **allowed-tools** | Bash, Read, Glob, Grep, AskUserQuestion |

# Multi-Model Code Review

Review local code changes using multiple AI models in parallel via GitHub Copilot CLI, then synthesize the results into unified, actionable feedback. This skill is read-only — it suggests changes but never edits or fixes code.

## Workflow

### 1. Pre-flight Check

Verify that GitHub Copilot CLI is installed and authenticated:

```bash
copilot --version 2>nul 2>/dev/null
```

If this fails, stop and tell the user:
> GitHub Copilot CLI is not installed or not on PATH. Install it with `npm install -g @github/copilot`, then run `copilot` and use `/login` to authenticate.

### 2. Determine File Scope

Parse `$ARGUMENTS` for a scope switch. If no switch is provided, default to diffing against master.

| Switch | Command | Scope |
|--------|---------|-------|
| *(default, no flag)* | `git diff --name-only master` | Full diff against master |
| `--staged` | `git diff --cached --name-only` | Staged files only |
| `--uncommitted` | `git diff --name-only HEAD` | All uncommitted changes |
| `--branch` | `git diff --name-only master...HEAD` | Branch commits only (excludes uncommitted work) |

Run the selected git command to get the list of changed files.

If the file list is empty, stop and tell the user:
> No changes found for the selected scope (`<switch used>`). Make sure you have changes relative to the target.

Display the resolved file list to the user before proceeding (informational — no confirmation gate needed).

### 3. Discover Available Models and Confirm Selection

Ask Copilot CLI for all available models:

```bash
copilot list-models 2>nul 2>/dev/null
```

Parse the output to get the full list of model IDs. From this list:
- Identify the latest/most capable **Google** model (Gemini family)
- Identify the latest/most capable **OpenAI** model (GPT/o-series family)
- If other providers are available (e.g., Anthropic, Meta), identify their latest too

Present model selection to the user using **AskUserQuestion**. For each provider, show the recommended pick as the first option with "(Recommended)" and list alternatives from the same provider. Example:

> "Which Google model should review your code?"
> - gemini-2.5-pro (Recommended)
> - gemini-2.0-flash
> - ...

> "Which OpenAI model should review your code?"
> - o3 (Recommended)
> - gpt-4.1
> - ...

Use the actual model IDs from the `list-models` output. Wait for the user to confirm before proceeding.

### 4. Identify Artifacts and Select Review Prompts

Read each changed file to understand its content. Detect the artifact type and assign the matching review prompt.

**Code files** (by extension: `.py`, `.js`, `.ts`, `.tsx`, `.java`, `.go`, `.rs`, `.c`, `.cpp`, `.rb`, `.cs`, `.swift`, `.kt`, `.php`, `.sh`, `.ps1`, `.bicep`, `.tf`, etc.):
```
You are a senior engineer doing a thorough code review. For each issue found, cite the specific file and line. Check for:
- Correctness and logic errors
- Error handling gaps
- Security vulnerabilities (injection, XSS, SSRF, auth bypass, secrets exposure)
- Performance concerns (N+1 queries, unnecessary allocations, missing caching)
- Race conditions or concurrency issues
- Code style consistency
Do NOT suggest fixes — only describe the issue and why it matters. Read and evaluate: <@file references>
```

**Config / Infrastructure files** (`.json`, `.yaml`, `.yml`, `.xml`, `.toml`, `.ini`, `.bicep`, `.tf`, `.dockerfile`, `Dockerfile`, `.env.example`):
```
You are a senior DevOps/infrastructure engineer reviewing configuration changes. For each issue found, cite the specific file and line. Check for:
- Invalid or deprecated syntax
- Security misconfigurations (open ports, permissive CORS, weak auth)
- Missing required fields
- Environment-specific values that shouldn't be hardcoded
- Drift from best practices
Do NOT suggest fixes — only describe the issue and why it matters. Read and evaluate: <@file references>
```

**Documentation / PRD files** (`.md`, `.txt`, `.rst` files with product/requirements/design language):
```
You are a senior product manager and architect reviewing documentation. For each issue found, cite the specific file and section. Check for:
- Completeness of requirements
- Technical feasibility concerns
- Ambiguous or contradictory statements
- Missing success metrics or acceptance criteria
- Gaps in error/edge case handling
Do NOT suggest fixes — only describe the issue and why it matters. Read and evaluate: <@file references>
```

**Fallback** (anything else or ambiguous):
```
You are a senior technical reviewer. For each issue found, cite the specific file and location. Check for:
- Gaps or missing requirements
- Architectural concerns
- Unclear or ambiguous sections
- Feasibility risks
- Things done well (brief)
Do NOT suggest fixes — only describe the issue and why it matters. Read and evaluate: <@file references>
```

For file type detection: check the extension first, then scan content for keywords if ambiguous. Group changed files by artifact type so each review prompt covers the right set of files.

### 5. Run All Reviews in Parallel

Determine the repo root:

```bash
git rev-parse --show-toplevel 2>nul 2>/dev/null
```

If not a git repo, use the current working directory.

For each confirmed model, launch a **background Bash task**. All models run simultaneously — they are independent.

**IMPORTANT:**
- Always include `--allow-all-paths --allow-all-tools` flags — copilot CLI in non-interactive mode (`-p`) needs explicit permissions to read files and use tools. Without these flags, reviews will fail with permission-denied errors.
- Use `@path/to/file` syntax for file references. Do NOT use `$(cat file)` — it fails on Windows.
- Always `cd` to the repo root first so `@relative/path` resolves correctly.
- If the total diff is very large (>50KB combined), warn the user before proceeding.
- If there are multiple artifact types, combine them into one prompt per model (so each model sees the full changeset with appropriate review instructions per file group).

```bash
cd <repo-root> && copilot --model <model-id> --allow-all-paths --allow-all-tools -p "<combined-review-prompt>" -s --no-color 2>nul 2>/dev/null
```

Run one task per model, all in parallel as background tasks.

### 6. Synthesize Feedback

After ALL model reviews complete, analyze and unify the results into a single structured report.

#### Agreement (High Confidence)
Issues flagged by **2 or more models**. These are the most reliable findings.
- List each issue with file + line reference
- Note which models agree
- Severity: critical / important / minor

#### Disagreements (Needs Human Judgment)
Issues where **only one model flagged it**, or models gave **conflicting assessments**.
- List each issue with the model's reasoning
- Note why models may disagree (ambiguity, context gap, style preference)
- Let the user decide

#### Actionable Changes (Prioritized)
A consolidated, prioritized list of concrete suggestions derived from all reviews:
- **Critical** — Bugs, security issues, data loss risks
- **Important** — Performance, error handling, logic gaps
- **Minor** — Style, naming, documentation

Each item includes:
- File and line reference
- Description of what to change and why
- Which model(s) suggested it

**Important:** Do NOT edit, fix, or write any code. Every suggestion is descriptive only.

#### Summary Stats
At the top of the report, include:
- Models used (with IDs)
- Scope switch used
- Number of files reviewed
- Total issues: N agreements, N disagreements, N actionable items

## Output Format

```
## Code Review Summary

- **Models**: gemini-2.5-pro, o3
- **Scope**: git diff master (default)
- **Files reviewed**: 12
- **Findings**: 4 agreements, 2 disagreements, 8 actionable items

---

### Agreements (High Confidence)

1. **[critical]** `src/api/auth.cs:47` — Missing null check on token payload before accessing claims. Both models flag this as a potential NullReferenceException in production.
   - *Flagged by: gemini-2.5-pro, o3*

2. ...

### Disagreements

1. `src/utils/cache.ts:23` — gemini-2.5-pro flags the TTL as too aggressive (60s). o3 considers it appropriate for this use case. **Human judgment needed.**

2. ...

### Actionable Changes

**Critical:**
1. `src/api/auth.cs:47` — Add null check before accessing token claims. (gemini-2.5-pro, o3)

**Important:**
2. `src/services/data.cs:112` — Consider batching database calls to avoid N+1 query. (o3)

**Minor:**
3. `src/models/user.cs:8` — Property naming inconsistent with rest of codebase. (gemini-2.5-pro)
```

## Notes

- Use `-s` (silent) flag for clean copilot output without usage stats
- Use `--no-color` to strip ANSI codes for readable output
- Use `2>nul 2>/dev/null` to suppress stderr on both Windows and Unix
- **Always use `@file` syntax** — `$(cat file)` and piping do NOT work with copilot-cli on Windows
- All models review independently before synthesis — never share one model's output with another
- This skill is strictly read-only: no Edit, no Write, no auto-fix
