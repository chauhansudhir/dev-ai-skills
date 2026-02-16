---
name: pr-check
description: "Pre-PR readiness check. Builds code, runs tests, invokes cross-model review, scans for security issues, simulates MerlinBot review, and offers to raise the PR when everything passes."
---

| Property | Value |
|----------|-------|
| **name** | pr-check |
| **description** | Pre-PR readiness check. Builds code, runs tests, invokes cross-model review, scans for security issues, simulates MerlinBot review, and offers to raise the PR when everything passes. |
| **argument-hint** | `[--staged \| --uncommitted \| --branch] [--skip-review] [--skip-tests]` |
| **disable-model-invocation** | true |
| **allowed-tools** | Bash, Read, Write, Edit, Glob, Grep, AskUserQuestion, Skill |

# PR Check

Run a full pre-PR readiness pipeline: build, test, review, security scan, and MerlinBot simulation. Only offers to raise the PR when all gates pass.

## Workflow

### 1. Parse Arguments

Parse `$ARGUMENTS` for switches:

**Scope switches** (same as other skills — determines which files are in scope):

| Switch | Command | Scope |
|--------|---------|-------|
| *(default, no flag)* | `git diff --name-only master` | Full diff against master |
| `--staged` | `git diff --cached --name-only` | Staged files only |
| `--uncommitted` | `git diff --name-only HEAD` | All uncommitted changes |
| `--branch` | `git diff --name-only master...HEAD` | Branch commits only |

**Optional skip flags:**

| Switch | Effect |
|--------|--------|
| `--skip-review` | Skip the cross-model review step (step 4) |
| `--skip-tests` | Skip the test run step (step 3) |

### 2. Build

Auto-detect the build system and run a full build. Fail fast if the build fails.

**Detection:**
- `.csproj` / `.sln` / `.slnx` → `dotnet build`
- `package.json` → `npm run build` or `yarn build`
- `pyproject.toml` / `setup.py` → `pip install -e .` or `python -m build`
- `Makefile` → `make`

**.NET (most common in this repo):**
```bash
dotnet build <solution-or-project> --verbosity minimal 2>nul
```

If multiple solutions exist, look for the root `.slnx` or `.sln` file.

**Gate:** If build fails, stop and report the errors. Do NOT proceed to further steps.

**Status:** Report `BUILD: PASS` or `BUILD: FAIL` with error summary.

### 3. Run Tests

Run the existing test suite. Do NOT write new tests — that's what `/add-tests` is for.

**Detection:** Find test projects by looking for `.csproj` files with test framework references (xunit, nunit, mstest) or `tests/` directories with pytest/jest config.

**.NET:**
```bash
dotnet test <test-project-or-solution> --no-build --verbosity normal 2>nul
```

**Python:**
```bash
pytest <test-directory> -v 2>nul
```

**JS/TS:**
```bash
npx jest --verbose 2>nul
```

Run tests for all test projects that cover the changed files. If the scope is narrow (e.g., `--staged` with 2 files), only run the relevant test projects.

**Gate:** If any tests fail, stop and report failures. Do NOT proceed.

**Status:** Report `TESTS: PASS (N passed)` or `TESTS: FAIL (N failed, M passed)`.

Skip this step if `--skip-tests` is provided. Report `TESTS: SKIPPED`.

### 4. Cross-Model Review

Invoke the `/review-code` skill to get multi-model code review via Copilot CLI.

Use the Skill tool to invoke `review-code`. Pass through the same scope switch the user provided (e.g., if user ran `/pr-check --staged`, invoke `/review-code --staged`).

Wait for the review to complete. The review-code skill will:
- Discover available models and ask the user to select
- Run parallel reviews via Copilot CLI
- Synthesize findings into agreements/disagreements/actionable items

**Gate:** This is informational — does not block. Report findings but let the user decide if any are blockers.

**Status:** Report `REVIEW: DONE (N agreements, M disagreements, K actionable)`.

Skip this step if `--skip-review` is provided. Report `REVIEW: SKIPPED`.

### 5. Security Scan

Run security checks on the changed files. Three layers:

#### 5a. Dependency Vulnerabilities

**.NET:**
```bash
dotnet list package --vulnerable --include-transitive 2>nul
```

**Python:**
```bash
pip audit 2>nul
```

**JS/TS:**
```bash
npm audit 2>nul
```

If the tool is not available, skip and note it.

#### 5b. Secrets / Credentials Scan

Search changed files for common secret patterns:

- API keys: patterns like `api[_-]?key\s*[:=]`, `apikey\s*[:=]`
- Connection strings: `Server=`, `Data Source=`, `AccountKey=`
- Tokens: `Bearer `, `token\s*[:=]`, `secret\s*[:=]`
- Private keys: `BEGIN.*PRIVATE KEY`
- Passwords: `password\s*[:=]` (excluding test files)
- Azure: `DefaultEndpointsProtocol=`, `SharedAccessKey=`
- AWS: `AKIA`, `aws_secret_access_key`

Use Grep to scan only the changed files (from step 1 scope). Exclude test files and mock data from false positives.

#### 5c. Security Pattern Review

Read the diff and flag:
- SQL string concatenation (injection risk)
- `HttpClient` without timeout
- Disabled SSL/TLS validation
- Hardcoded URLs with credentials
- `[AllowAnonymous]` on sensitive endpoints
- Missing input validation on controller actions
- `eval()`, `exec()`, `Process.Start()` with user input
- Overly permissive CORS
- Missing `[Authorize]` attributes

**Gate:** Secrets found → FAIL (block PR). Vulnerabilities/patterns → WARN (report but don't block).

**Status:**
- `SECURITY: PASS` — no issues
- `SECURITY: WARN (N vulnerabilities, M patterns)` — findings but not blocking
- `SECURITY: FAIL (secrets detected)` — hard block

### 6. MerlinBot Simulation

Simulate what MerlinBot would flag after PR creation. Read the full diff and generate:

#### 6a. PR Summary

Generate a concise PR summary from the diff:
- What changed (1-3 sentences)
- Key files modified
- Type of change (feature, bugfix, refactor, infra, docs)

#### 6b. Diff Review

Review the full diff for the categories MerlinBot checks:

**Code Smells:**
- Long methods (>50 lines)
- Deep nesting (>3 levels)
- Duplicate code across changed files
- Magic numbers/strings without constants
- Unused variables or imports
- Methods with too many parameters (>5)

**Potential Bugs:**
- Null dereference risks (missing null checks)
- Off-by-one errors in loops/slicing
- Unchecked return values
- Type casting without validation
- Resource leaks (disposables not disposed)
- Async void methods (except event handlers)

**Error Handling Gaps:**
- Empty catch blocks
- Catching generic `Exception` without re-throw or logging
- Missing try/catch on I/O, network, or database operations
- No retry logic on transient failures
- Missing cancellation token propagation

**Performance Issues:**
- N+1 query patterns
- Unbounded collection growth
- Synchronous I/O in async methods
- String concatenation in loops (use StringBuilder)
- LINQ `.ToList()` followed by another LINQ operation
- Missing pagination on database queries

**Security Patterns:**
- Same checks as step 5c (reinforced from a different angle)
- Additionally: missing authorization, improper data exposure in API responses

For each finding, cite the file and approximate line.

**Gate:** Informational — does not block. These are warnings for the developer.

**Status:** Report `MERLINBOT: N code smells, M bugs, K error handling, L performance, J security`.

### 7. Final Report and PR Gate

Present a consolidated dashboard:

```
## PR Readiness Report

| Step | Status | Details |
|------|--------|---------|
| Build | PASS | dotnet build succeeded |
| Tests | PASS | 42 passed, 0 failed |
| Review | DONE | 3 agreements, 1 disagreement, 5 actionable |
| Security | WARN | 2 vulnerable packages, 0 secrets |
| MerlinBot | INFO | 2 code smells, 1 bug, 0 error handling, 1 performance, 0 security |

### Blocking Issues
- None (or list blockers)

### Warnings
- 2 NuGet packages have known vulnerabilities (see Security section)
- 1 potential bug flagged by MerlinBot (see MerlinBot section)

### PR Summary (for your PR description)
<auto-generated summary from step 6a>
```

#### Decision Gate

If there are **blocking issues** (build fail, test fail, secrets detected):
> Cannot raise PR — fix the blocking issues above first.

If there are **only warnings or clean**:

Ask the user via `AskUserQuestion`:
> "All gates passed. Ready to raise the PR?"
> - Yes, create PR now
> - No, I'll fix the warnings first
> - Just show the report, I'll raise it manually

If user says **yes**, create the PR:
```bash
gh pr create --title "<auto-generated-title>" --body "<PR-summary-from-step-6a + readiness-report>"
```

Use the PR summary from step 6a as the PR body, appended with the readiness report stats.

If user says **no** or **manual**, just display the report and stop.

## Important Rules

1. **Fail fast** — if build or tests fail, stop immediately. Don't run review/security on broken code.
2. **Never fix code** — this skill reports issues, it doesn't fix them. Use `/add-tests` or manual edits.
3. **Secrets are a hard block** — never offer to raise a PR if secrets are detected in changed files.
4. **Review is informational** — cross-model review findings don't block, but they're visible.
5. **MerlinBot sim is advisory** — helps catch things before the real MerlinBot runs post-PR.
6. **Respect skip flags** — `--skip-review` and `--skip-tests` skip those steps cleanly.

## Notes

- The Skill tool is used to invoke `/review-code` — this keeps the review logic in one place
- For .NET builds, look for the root `.slnx` or `.sln` to build everything at once
- `dotnet test --no-build` saves time when build already passed in step 2
- MerlinBot simulation is a best-effort local approximation — the real MerlinBot may catch additional things
- The auto-generated PR summary can be edited by the user before submission
- Use `2>nul 2>/dev/null` to suppress stderr on both Windows and Unix
