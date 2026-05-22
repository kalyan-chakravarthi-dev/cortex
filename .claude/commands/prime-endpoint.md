---
description: Learn how to build new API endpoints end-to-end
argument-hint: [issue-numbers]
---

# Prime Endpoint: How to Build New Endpoints

**Input**: $ARGUMENTS

## Objective

Understand the full endpoint pattern from database to UI so you can build new endpoints correctly.

## Process

### Step 0: Load Issue Context (if provided)

The argument is an optional GitHub issue number or comma-separated list (e.g., `42` or `42,43,44`). A ref may be qualified with its repo as `owner/repo#42`.

If GitHub issues are provided:
1. Resolve `owner`/`repo` — from a qualified ref, or from the current git remote (`git remote get-url origin`)
2. For each issue number, call `mcp__github__get_issue` with `owner`, `repo`, and `issue_number` to fetch the title, body, acceptance criteria, and labels
3. Use this context to inform your understanding of what work is expected

### Step 1: Analyze the Codebase

Study these files in order (this is the full data flow for the polls feature):

1. **Models**: `src/features/polls/models.ts` — TypeScript types inferred from schema
2. **Schemas**: `src/features/polls/schemas.ts` — Zod validation for inputs
3. **Repository**: `src/features/polls/repository.ts` — Drizzle queries (no business logic here)
4. **Service**: `src/features/polls/service.ts` — business logic, calls repository, throws typed errors
5. **Errors**: `src/features/polls/errors.ts` — custom error classes with HTTP status codes
6. **Actions**: `src/features/polls/actions.ts` — Server Actions called by Client Components
7. **Components**: `src/features/polls/components/` — forms use `useActionState` to call Server Actions

## Output

Produce a scannable summary of what you learned:

- **Type Flow**: Models inferred from Drizzle schema → used in service → passed to components
- **Validation**: Zod schemas in `schemas.ts` validated in service layer (not middleware)
- **Service Pattern**: Service calls repository, catches DB errors, throws domain errors
- **Server Action Pattern**: Action validates, calls service, catches domain errors, returns state object
- **Component Pattern**: Client Components use `useActionState(action, initialState)` for mutations; Server Components fetch directly from service for reads

Use bullet points. Keep it concise.
