# dev-ai-skills

Developer workflow skills for Claude Code. Structured thinking, implementation planning, branch setup, cross-model code review, test generation with coverage, and pre-PR readiness checks.

## Skills

| Skill | Description |
|-------|-------------|
| `/brainstorm` | Structured think-before-you-code analysis. Produces requirements breakdown, edge case inventory, tradeoffs matrix, and architecture impact assessment. |
| `/write-plan` | Generate a detailed implementation plan saved to `/docs/plans/`. Breaks work into phases with file-level tasks, dependencies, and acceptance criteria. |
| `/start-work` | Prepare a new working branch from latest master. Checks for uncommitted changes, fetches latest, creates a properly named branch. |
| `/review-code` | Multi-model code review via GitHub Copilot CLI. Runs parallel reviews from multiple AI models, then synthesizes into unified feedback with agreements, disagreements, and prioritized suggestions. |
| `/add-tests` | Write tests for changed code and iterate until coverage target (default 80%) is met. Auto-detects test framework, follows project conventions. |
| `/pr-desc` | Generate a clean PR title and description. Summarizes what changed, why, and how it was tested — no file lists, no AI attribution. |
| `/pr-check` | Full pre-PR readiness pipeline: build, test, cross-model review, security scan, MerlinBot simulation. Offers to raise the PR when all gates pass. |

## Usage

```
/brainstorm add cosmosdb support for recommendations
/write-plan add cosmosdb support for recommendations
/start-work add cosmosdb support for recommendations
/review-code --staged
/add-tests --target 90
/pr-desc
/pr-check --skip-review
```

### Scope switches

All file-scoped skills support the same switches:

| Switch | Scope |
|--------|-------|
| *(default)* | Full diff against master |
| `--staged` | Staged files only |
| `--uncommitted` | All uncommitted changes |
| `--branch` | Branch commits only (excludes uncommitted work) |

## Prerequisites

- **Git** — all skills use git for branch management and diff scoping
- **GitHub Copilot CLI** — required by `/review-code` (install with `npm install -g @github/copilot`)
- **gh CLI** — required by `/pr-desc` and `/pr-check` for PR creation
- **dotnet / pytest / jest** — test runners detected automatically by `/add-tests` and `/pr-check`

## Installation

```
/plugin marketplace add suchauhan/dev-ai-skills
/plugin install dev-ai-skills@dev-ai-skills
```

Restart Claude Code after installing.

## Project Structure

```
dev-ai-skills/
  .claude-plugin/
    plugin.json            # Plugin manifest
    marketplace.json       # Marketplace catalog
  skills/
    brainstorm/SKILL.md    # Think-before-you-code analysis skill
    write-plan/SKILL.md    # Implementation planning skill
    start-work/SKILL.md    # Branch setup skill
    review-code/SKILL.md   # Multi-model code review skill
    add-tests/SKILL.md     # Test generation skill
    pr-desc/SKILL.md        # PR title and description generator
    pr-check/SKILL.md      # Pre-PR readiness check skill
```

## Author

suchauhan
