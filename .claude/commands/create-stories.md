---
description: Generate GitHub Issues (user stories) from a PRD
argument-hint: <path-to-prd> [--repo OWNER/REPO] [--milestone MILESTONE]
---

# Create GitHub Issues from PRD

Generate structured user stories from a Product Requirements Document. When the GitHub MCP server is configured, automatically creates the stories as GitHub Issues.

**Input**: $ARGUMENTS

---

## Phase 1: LOAD

Read the PRD file provided as input. If no path given, look for:
1. `.agents/PRDs/*.prd.md` files
2. `PRD.md` at project root
3. Ask the user which PRD to use

Extract:
- User stories already defined in the PRD
- Acceptance criteria from success criteria and requirements
- Implementation phases and their deliverables
- Technical constraints and dependencies

Parse optional flags from arguments:
- `--repo` or `-r`: Target repository as `owner/repo` (e.g., `acme/web`). If omitted, infer it from the current git remote (`git remote get-url origin`); if that fails, ask the user.
- `--milestone` or `-m`: Milestone title or number to group the stories under (the GitHub analog of a Jira epic). Optional.

---

## Phase 2: ANALYZE

### Break Down into Stories

For each feature or requirement in the PRD:

1. **Create a user story** in the format:
   ```
   As a [user type], I want to [action], so that [benefit]
   ```

2. **Define acceptance criteria** (3-5 per story):
   ```
   Given [context], when [action], then [expected result]
   ```

3. **Estimate complexity**: Small / Medium / Large
   - Small: Single file change, clear implementation
   - Medium: Multiple files, some design decisions
   - Large: Cross-cutting concerns, architecture changes

4. **Identify dependencies** between stories

### Story Categories

Group stories by type and map each to a GitHub label:
- **Feature**: New functionality → label `enhancement`
- **Enhancement**: Improvement to existing functionality → label `enhancement`
- **Bug**: Fix for known issues → label `bug`
- **Technical**: Infrastructure, refactoring, tooling → label `chore`
- **Spike**: Research or investigation needed → label `spike`

---

## Phase 3: STRUCTURE

### For Each Story, Create

```markdown
## [STORY-ID] Story Title

**Type**: Feature | Enhancement | Technical | Spike
**Labels**: (e.g., `enhancement`, plus area labels like `frontend`, `backend`, `api`, `database`)
**Priority**: High | Medium | Low
**Complexity**: Small | Medium | Large
**Phase**: (from PRD implementation phases)
**Milestone**: (from --milestone, if provided)

### Description
As a [user type], I want to [action], so that [benefit].

### Acceptance Criteria
- [ ] Given [context], when [action], then [result]
- [ ] Given [context], when [action], then [result]
- [ ] Given [context], when [action], then [result]

### Technical Notes
- Key implementation details
- Files likely to be modified
- Patterns to follow (reference CLAUDE.md or project conventions)

### Dependencies
- Blocked by: [other story IDs]
- Blocks: [other story IDs]
```

### Ordering

Order stories by:
1. Phase (from PRD implementation phases)
2. Dependencies (blocked stories come after their blockers)
3. Priority (High first within each phase)

---

## Phase 4: VALIDATE

Before output, verify:
- [ ] Every PRD requirement maps to at least one story
- [ ] No story is too large (break down if > 1 day of work)
- [ ] Acceptance criteria are testable and specific
- [ ] Dependencies form a valid DAG (no circular dependencies)
- [ ] Stories cover the full SDLC: types, validation, services, routes, UI, tests
- [ ] Each story can be independently reviewed and merged

---

## Phase 5: OUTPUT

Create the directory if it doesn't exist: `mkdir -p .agents/stories`

Save the stories to `.agents/stories/` directory as a markdown file.

---

## Phase 6: GITHUB INTEGRATION (when MCP is available)

**Check if the GitHub MCP server is available.** Look for tools prefixed with `mcp__github__` (e.g., `mcp__github__create_issue`, `mcp__github__get_issue`, `mcp__github__list_issues`). If available, offer to push stories directly to GitHub Issues.

### If the GitHub MCP server IS available:

1. **Resolve the target repository** into `owner` and `repo`:
   - Use the `--repo` flag if provided.
   - Otherwise run `git remote get-url origin` and parse `owner/repo` from the URL.
   - If neither works, ask the user. Every issue tool call needs `owner` and `repo`.

2. **Validate the milestone** before creating issues (if `--milestone` was provided):
   - Call `mcp__github__list_issues` (or `mcp__github__search_issues`) to confirm the repo is reachable.
   - Confirm the milestone exists; if it does not, ask whether to create it or proceed without one. `create_issue` takes `milestone` as a milestone **number**, so resolve the title to its number first.

3. **Ask the user** before creating issues:
   ```
   I've generated {count} stories. Would you like me to create these as GitHub Issues?
   - Repo: {owner}/{repo} (or ask if not resolved)
   - Milestone: {MILESTONE} (or "none")
   ```

4. **If user confirms**, create issues in **dependency order** (blockers first, so their numbers exist before dependents reference them) using `mcp__github__create_issue` for each story with these parameters:
   - `owner`: The repo owner
   - `repo`: The repo name
   - `title`: Story title
   - `body`: Full description + acceptance criteria (as a markdown checklist) + technical notes. For dependent stories, include a `Blocked by #N` line referencing the real issue numbers of already-created blockers.
   - `labels`: Array mapped from the story category plus any area labels, e.g. `["enhancement", "frontend"]`. Use `["bug"]` for bugs, `["chore"]` for technical, `["spike"]` for spikes.
   - `assignees`: Optional — only if the user specifies.
   - `milestone`: The milestone **number** from step 2 (omit if none).

5. **Capture the returned issue number** for each created issue. Track the mapping of `[STORY-ID] → #number` so dependency references resolve correctly.

6. **Record dependency links** between stories. GitHub has no first-class "blocks" link, so express dependencies in the issue body:
   - In each dependent issue's body, include `Blocked by #N` (and optionally a task-list `- [ ] #N`).
   - If a blocker is created after a dependent (unavoidable cycle in ordering), call `mcp__github__update_issue` afterward to patch the body with the real number.

7. **Report created issues**:
   ```markdown
   ## GitHub Issues Created

   | # | Title | Labels | Priority |
   |---|-------|--------|----------|
   | #12 | Story title | enhancement, api | High |
   | #13 | Story title | chore | Medium |
   ...

   **Repo**: {owner}/{repo}
   **Milestone**: {MILESTONE or "none"}
   **Issues**: https://github.com/{owner}/{repo}/issues
   ```

### If the GitHub MCP server is NOT available:

Output the stories as markdown only and note:
```
The GitHub MCP server is not configured or its token is missing. To push stories to GitHub Issues automatically:
1. Create a GitHub Personal Access Token with `repo` scope (classic) or `Issues: read & write` + `Contents: read` (fine-grained).
2. Expose it as the `GITHUB_PERSONAL_ACCESS_TOKEN` environment variable — `.mcp.json` reads it from there.
3. Re-run this command.

Alternatively, create them now with the gh CLI (requires `gh auth login`):
  gh issue create --repo OWNER/REPO --title "..." --body "..." --label enhancement --milestone "..."
```

---

## Tips

- Keep stories small enough to complete in 1-2 days
- Acceptance criteria should be verifiable without asking the author
- Technical stories need acceptance criteria too (build passes, tests pass, etc.)
- Include a "definition of done" story if the team doesn't have one
- Reference the PRD section for each story so reviewers can trace back
- Issue bodies are markdown by default on GitHub — checklists, code blocks, and `#`-references render automatically
- Make sure labels exist in the repo before assigning them; create missing labels with `mcp__github__create_issue` failures as a signal, or pre-create them with the gh CLI
