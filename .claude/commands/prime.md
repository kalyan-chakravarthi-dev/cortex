---
description: Prime agent with codebase understanding
argument-hint: [issue-numbers]
---

# Prime: Load Project Context

**Input**: $ARGUMENTS

## Objective

Build comprehensive understanding of this codebase by analyzing structure and key files.

## Process

### Step 0: Load Issue Context (if provided)

The argument is an optional GitHub issue number or comma-separated list (e.g., `42` or `42,43,44`). A ref may be qualified with its repo as `owner/repo#42`.

If GitHub issues are provided:
1. Resolve `owner`/`repo` — from a qualified ref, or from the current git remote (`git remote get-url origin`)
2. For each issue number, call `mcp__github__get_issue` with `owner`, `repo`, and `issue_number` to fetch the title, body, acceptance criteria, and labels
3. Use this context to inform your understanding of what work is expected

### Step 1: Analyze the Codebase

1. Read `CLAUDE.md` and `CODEBASE-GUIDE.md` for project conventions
2. Study the feature slice (`src/features/polls/`)
3. Study the app routes (`src/app/`)
4. Check recent commits with `git log --oneline -5`

## Output

Produce a scannable summary of what you learned:

- **Project Purpose**: One sentence
- **Tech Stack**
  - Frontend: framework, UI library, state management
  - Backend: framework, database, validation
- **Data Model**: Core entities
- **Key Patterns**: Database, API, state management patterns
- **Current State**: Recent commits, current branch

Use bullet points. Keep it concise.
