---
description: Prime agent with client/frontend codebase understanding
argument-hint: [issue-numbers]
---

# Prime Client: Load Frontend Context

**Input**: $ARGUMENTS

## Objective

Build comprehensive understanding of the client codebase by analyzing structure and key files.

## Process

### Step 0: Load Issue Context (if provided)

The argument is an optional GitHub issue number or comma-separated list (e.g., `42` or `42,43,44`). A ref may be qualified with its repo as `owner/repo#42`.

If GitHub issues are provided:
1. Resolve `owner`/`repo` — from a qualified ref, or from the current git remote (`git remote get-url origin`)
2. For each issue number, call `mcp__github__get_issue` with `owner`, `repo`, and `issue_number` to fetch the title, body, acceptance criteria, and labels
3. Use this context to inform your understanding of what work is expected

### Step 1: Analyze the Codebase

1. Study the app routes (`src/app/`) — pages, layouts, loading/error boundaries
2. Study the feature components (`src/features/polls/components/`)
3. Study the shared UI primitives (`src/components/ui/`)
4. Check `package.json` for frontend dependencies

## Output

Produce a scannable summary of what you learned:

- **Purpose**: What the UI does
- **Tech Stack**: Next.js App Router, shadcn/ui, Tailwind 4
- **Components**: Key components and their responsibilities
- **Data Flow**: Server Components fetch data directly; Client Components use Server Actions for mutations
- **Patterns**: Server vs Client component split, how forms use Server Actions with `useActionState`

Use bullet points. Keep it concise.
