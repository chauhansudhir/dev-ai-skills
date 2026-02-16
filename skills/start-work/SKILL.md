---
name: start-work
description: "Prepare a new working branch from latest master. Checks for uncommitted changes, fetches latest, creates a properly named branch, and gets you ready to code."
---

| Property | Value |
|----------|-------|
| **name** | start-work |
| **description** | Prepare a new working branch from latest master. Checks for uncommitted changes, fetches latest, creates a properly named branch, and gets you ready to code. |
| **argument-hint** | `<description of the work>` |
| **disable-model-invocation** | true |
| **allowed-tools** | Bash, Read, Glob, Grep, AskUserQuestion |

# Start Work

Prepare a clean new working branch from the latest master. Ensures no uncommitted work is lost, fetches latest, and creates a branch following the team naming convention.

The user invokes this skill as `/start-work <description of work>`. The work description is available as `$ARGUMENTS`.

## Workflow

### 1. Get User Alias

Extract the current user's alias from git config:

```bash
git config user.email
```

Parse the alias from the email — take the part before `@` (e.g., `suchauhan@microsoft.com` → `suchauhan`).

If git email is not set, try:
```bash
whoami
```

And extract the username from the output.

### 2. Check for Uncommitted Changes

Run git status to detect any uncommitted work:

```bash
git status --porcelain
```

**If the working tree is clean** (empty output) → proceed to step 3.

**If there are uncommitted changes** (output is not empty), show the user what's pending:

```bash
git status --short
```

Then ask via `AskUserQuestion`:

> "You have uncommitted changes. What would you like to do?"
> - **Stash changes (Recommended)** — `git stash push -m "auto-stash before start-work"` — you can pop them later with `git stash pop`
> - **Abort** — stop here so you can commit or handle changes manually

**If user chooses stash:**
```bash
git stash push -m "auto-stash before start-work: <current-branch-name>"
```
Confirm stash was successful, then proceed.

**If user chooses abort:** Stop and tell the user:
> Aborted. Handle your uncommitted changes and run `/start-work` again.

### 3. Choose Base Branch

First, note the current branch name:

```bash
git branch --show-current
```

Ask the user via `AskUserQuestion`:

> "Where should the new branch start from?"
> - **origin/master (Recommended)** — latest master, clean start
> - **Current branch (`<current-branch-name>`)** — branch off your current work

**If user chooses origin/master:**

Fetch the latest:
```bash
git fetch origin master
```

The base ref is `origin/master`. We will use this when creating the branch in step 5.

**If user chooses current branch:**

The base ref is the current HEAD. No fetch needed — just note the current branch as the base.

### 4. Generate Branch Name

The branch naming convention is:
```
users/<alias>/plgrecsys-<descriptive-kebab-case>
```

**From `$ARGUMENTS`, generate a branch name:**

1. Take the user's work description (e.g., "add cosmosdb support for recommendations")
2. Convert to kebab-case: lowercase, spaces to hyphens, remove special characters
3. Keep it concise (3-5 words max)
4. Prefix with `plgrecsys-`
5. Full path: `users/<alias>/plgrecsys-<name>`

**Examples:**
- "add cosmosdb support" → `users/suchauhan/plgrecsys-add-cosmosdb-support`
- "fix redis cache warmup issue" → `users/suchauhan/plgrecsys-fix-redis-cache-warmup`
- "implement recommendation post endpoint" → `users/suchauhan/plgrecsys-recommendation-post-endpoint`
- "setup deployment alerts" → `users/suchauhan/plgrecsys-setup-deployment-alerts`

Present the suggested branch name to the user via `AskUserQuestion`:

> "Branch name for your new work?"
> - `users/<alias>/plgrecsys-<generated-name>` (Recommended) — AI-suggested based on your description
> - Enter full branch name — I'll type my own complete branch name
> - Enter just the suffix — keep `users/<alias>/plgrecsys-` prefix, I'll provide the rest

Wait for the user's choice:
- If they accept the recommendation → use it as-is
- If they choose "Enter full branch name" → they type via "Other" input, use exactly what they provide (no prefix enforcement)
- If they choose "Enter just the suffix" → they type via "Other" input, prepend `users/<alias>/plgrecsys-` to their input

### 5. Create the Branch

Create and switch to the new branch **from the chosen base ref** (step 3):

**If base is origin/master:**
```bash
git checkout -b <branch-name> origin/master
```

**If base is current branch:**
```bash
git checkout -b <branch-name>
```

The key difference: `git checkout -b <name> origin/master` creates the branch from origin/master regardless of current HEAD. Without the base ref, it branches from wherever HEAD is.

Verify the branch was created:

```bash
git branch --show-current
```

If a branch with this name already exists, warn the user and ask via `AskUserQuestion`:
> "Branch `<name>` already exists. What would you like to do?"
> - Append a suffix (e.g., `-v2`)
> - Enter a different name
> - Abort

### 6. Success / Failure Output

**On success**, print a large colored success banner. Use ANSI escape codes for green bold text:

```bash
echo.
echo [92m╔══════════════════════════════════════════════════════════╗[0m
echo [92m║                                                          ║[0m
echo [92m║   ██╗   ██╗ ██████╗ ██╗   ██╗    █████╗ ██████╗ ███████╗ ║[0m
echo [92m║   ╚██╗ ██╔╝██╔═══██╗██║   ██║   ██╔══██╗██╔══██╗██╔════╝ ║[0m
echo [92m║    ╚████╔╝ ██║   ██║██║   ██║   ███████║██████╔╝█████╗   ║[0m
echo [92m║     ╚██╔╝  ██║   ██║██║   ██║   ██╔══██║██╔══██╗██╔══╝   ║[0m
echo [92m║      ██║   ╚██████╔╝╚██████╔╝   ██║  ██║██║  ██║███████╗ ║[0m
echo [92m║      ╚═╝    ╚═════╝  ╚═════╝    ╚═╝  ╚═╝╚═╝  ╚═╝╚══════╝ ║[0m
echo [92m║                                                          ║[0m
echo [92m║     ██████╗ ███████╗ █████╗ ██████╗ ██╗   ██╗██╗         ║[0m
echo [92m║     ██╔══██╗██╔════╝██╔══██╗██╔══██╗╚██╗ ██╔╝██║         ║[0m
echo [92m║     ██████╔╝█████╗  ███████║██║  ██║ ╚████╔╝ ██║         ║[0m
echo [92m║     ██╔══██╗██╔══╝  ██╔══██║██║  ██║  ╚██╔╝  ╚═╝         ║[0m
echo [92m║     ██║  ██║███████╗██║  ██║██████╔╝   ██║   ██╗         ║[0m
echo [92m║     ╚═╝  ╚═╝╚══════╝╚═╝  ╚═╝╚═════╝    ╚═╝   ╚═╝         ║[0m
echo [92m║                                                          ║[0m
echo [92m║   YOU ARE READY TO START YOUR NEW WORK!                  ║[0m
echo [92m║                                                          ║[0m
echo [92m║   Branch: <branch-name>                                  ║[0m
echo [92m║   Base:   origin/master                                  ║[0m
echo [92m║                                                          ║[0m
echo [92m╚══════════════════════════════════════════════════════════╝[0m
echo.
```

Use `cmd /c` on Windows to run the echo commands with ANSI codes. Alternatively, use PowerShell:

```powershell
Write-Host ""
Write-Host "  ================================================" -ForegroundColor Green
Write-Host "  YOU ARE READY TO START YOUR NEW WORK!" -ForegroundColor Green -BackgroundColor Black
Write-Host "  ================================================" -ForegroundColor Green
Write-Host ""
Write-Host "  Branch: <branch-name>" -ForegroundColor Cyan
Write-Host "  Base:   origin/master" -ForegroundColor Cyan
Write-Host ""
```

The key requirement is large, green, clearly visible text confirming success.

**On failure** (branch creation failed, checkout failed, etc.), print a large red error banner:

```powershell
Write-Host ""
Write-Host "  ================================================" -ForegroundColor Red
Write-Host "  FAILED TO CREATE NEW BRANCH" -ForegroundColor Red -BackgroundColor Black
Write-Host "  ================================================" -ForegroundColor Red
Write-Host ""
Write-Host "  Error: <error message>" -ForegroundColor Yellow
Write-Host ""
```

The key requirement is large, red, clearly visible text indicating failure with the error details.

## Important Rules

1. **Never lose uncommitted work** — always offer to stash before switching branches
2. **Always fetch latest** — ensure the new branch starts from the most recent master
3. **Enforce naming convention** — all branches must be `users/<alias>/plgrecsys-<name>`
4. **Confirm branch name** — always show the suggested name and let the user approve or customize
5. **Auto-detect user alias** — from git email, never hardcode

## Notes

- If `$ARGUMENTS` is empty, ask the user to describe their work via `AskUserQuestion`
- The stash message includes the previous branch name so the user can identify it later
- Use `git checkout -b <name> origin/master` to create from origin/master without needing to checkout master first
- When branching from current branch, no fetch is needed — just `git checkout -b <name>` from current HEAD
- Branch names should be concise — AI should trim verbose descriptions to 3-5 keyword kebab-case
- If a branch with the same name already exists, warn the user and suggest appending a suffix or choosing a different name
