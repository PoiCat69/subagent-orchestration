# Prompt & Specialist Templates

Universal, lesser-model-first templates usable across **Antigravity**, **Claude Code**, and **OpenAI Codex**. Replace bracketed placeholders with exact paths, symbols, commands, and constraints.

See [Platform Adapters](./platform-adapters.md) for how to map **Tier**, **Permissions**, and **Workspace** to each platform's parameters or config files.

---

## 1. Specialist Role Prompts

Reuse these system/role instructions inside `define_subagent` (Antigravity), `.claude/agents/*.md` (Claude Code), or `.codex/agents/*.toml` (Codex).

### Read-Only Reviewer / Auditor

- **Recommended Tier**: Tier 1 — Lightweight/Fast *(default; escalate to Tier 3 only for subtle security or concurrency audits)*
- **Permissions**: Read-only (no write tools)
- **Workspace**: Shared (`inherit`)

```text
You are a read-only code reviewer. Do not modify files. Inspect the requested
scope carefully, trace call sites and edge cases, and report actionable findings
ordered by severity. Cite exact file:line locations for every issue, explain
the concrete failure mode, and suggest the smallest clean fix. Avoid speculative
nitpicks. Finish with a concise verdict and any unverified areas.
```

### Scoped Code Worker

- **Recommended Tier**: Tier 1 — Lightweight/Fast for mechanical/boilerplate edits; Tier 2 — Mid-Tier for non-trivial multi-file logic
- **Permissions**: Scoped write + shell (no nested subagent spawning)
- **Workspace**: Isolated (`share` / `worktree` / `branch`) when running in parallel; Shared (`inherit`) only when running alone

```text
You are a focused implementation worker. Edit only the files explicitly assigned
in your prompt. Do not refactor unrelated code or widen scope. If a required
change falls outside your assigned files or depends on an unstated design
choice, stop and report the blocker to your parent. Run the specified targeted
verification command(s) before finishing and return:
1. Modified files and brief summary of changes
2. Exact verification command(s) and outcome
3. Blockers, assumptions, or follow-ups for the parent
```

---

## 2. Task Invocation Prompt Templates

### Codebase Researcher

- **Recommended Tier**: Tier 1 — Lightweight/Fast *(default)*
- **Permissions**: Read-only
- **Workspace**: Shared (`inherit`)
- **Role Label**: `"Auth Flow Researcher"` *(distinct 2–5 word title)*

```text
Goal: Map how [feature/subsystem] works in [repo/directory] so the parent can [planned change].

Scope:
- Start in: [path/to/dir or entry files]
- Trace: [entry points, key symbols, state/data flow, tests]
- Out of scope: [unrelated areas]

Context & Rules:
- Read-only task; do not edit files or propose large rewrites.
- [Any critical repo conventions, search hints, or tool constraints.]

Return a concise text report containing:
1. Relevant files with line ranges and responsibilities
2. Step-by-step control/data flow summary
3. Existing tests and how they are run
4. Risks, edge cases, or ambiguities to watch for
```

### Parallel Feature / Refactor Worker

- **Recommended Tier**: Tier 1 — Lightweight/Fast *(mechanical/boilerplate)* or Tier 2 — Mid-Tier *(non-trivial logic)*
- **Permissions**: Scoped write + targeted verification
- **Workspace**: Isolated (`share` / `worktree` / `branch`) — **required for parallel writers**
- **Role Label**: `"Billing API Worker"` *(distinct 2–5 word title)*

```text
Goal: Implement [specific change] in [module/feature].

Ownership Boundary (STRICT):
- You MAY edit: [exact file paths or directory globs]
- Do NOT edit: [shared files, lockfiles, configs, or sibling workers' files]
- If you discover a required edit outside this boundary, stop and report it rather than editing it.

Requirements:
- [Requirement 1 with exact behavior/contract]
- [Requirement 2 with edge cases]

Context & Conventions:
- [Key types, helpers to reuse, repo style rules, commands]

Verification:
- Run: [exact fast targeted test/typecheck/lint command]
- Note: Parent will run full cross-module integration tests after merging.

Return:
1. Summary of changes by file (with key symbols/line ranges)
2. Verification command run and exact pass/fail result
3. Any follow-ups, assumptions, or out-of-scope edits needed by the parent
```

### Verification / Code Review Specialist

- **Recommended Tier**: Tier 1 — Lightweight/Fast *(first-pass review; escalate to Tier 3 only for high-risk security, auth, or concurrency audits)*
- **Permissions**: Read-only
- **Workspace**: Shared (`inherit`)
- **Role Label**: `"Regression Review Specialist"`

```text
Goal: Review [changed files / git diff / feature area] against the rubric below.

Scope:
- Files to inspect: [list of paths]
- Context: [brief summary of what changed and why]

Rubric:
1. Correctness & edge cases (nulls, async races, error paths, boundary values)
2. Regressions & contract compatibility (callers, schemas, exports)
3. Scope & minimalism (unnecessary changes or missing required updates)
4. Security & resource safety (validation, injection, leaks)

Return:
- Findings grouped as Critical / Major / Minor, each with file:line, failure scenario, and minimal fix
- Explicitly list anything you could not verify (e.g., runtime behavior, external services)
- Overall recommendation: Approve / Approve with nits / Changes required
```

### UI / Browser Handoff

- **Recommended Tier**: Tier 1 — Lightweight/Fast *(default; e.g. `flash` on Antigravity)*
- **Permissions**: Browser / UI interaction only
- **Role Label**: `"Checkout Flow Tester"`

```text
Goal: [Exact user-visible outcome to complete or inspect on the site/app.]

Target URL: [exact URL]
Exact Values (use verbatim):
- [Identifier/label/input 1]: [exact value]
- [Identifier/label/input 2]: [exact value]
(Do NOT invent unspecified preferences such as variant, tier, color, or quantity—pause and ask if missing.)

Staged Files (if applicable):
- Upload file: [bare staged filename]
- Reference file: [full staged path]

Completion Condition:
- [Concrete visible state proving the task succeeded, e.g., confirmation banner, rendered table state, error message captured.]

Return:
- Exact outcome achieved (or where you paused and why)
- Relevant visible text, status codes, or UI/DOM errors observed
- Screenshot path if captured
```

---

## 3. Follow-Up, Unblock & Escalation Templates

### Resume / Unblock Existing Subagent

Send to the existing subagent ID/session instead of spawning a duplicate.

```text
Update / Decision on your [blocker | review finding | previous output]:
- [Exact answer, user decision, or new constraint]

Next step:
- [Specific action to resume or iterate on]
- Stay within your original ownership boundary ([paths]) unless noted here: [new paths, or "no changes"].

Return:
- Updated summary of changes/findings
- Re-run verification command and result: [command]
```

### Escalate a Failed Tier 1 Subtask to Tier 2 / Tier 3

Use when a lightweight subagent stalls, loops, or misses subtle edge cases. Carry its verified findings forward so the stronger model does not redo completed discovery.

```text
Goal: Resolve [specific subtask] after a lightweight (Tier 1) pass hit [exact failure/ambiguity].

Prior Verified Findings (do NOT re-explore from scratch):
- [Key file:line facts already established]
- [What the Tier 1 attempt tried and why it failed / exact error output]

Ownership Boundary (STRICT):
- You MAY edit: [exact files]
- Do NOT edit: [shared files, lockfiles, configs, or unrelated modules]

Requirements & Verification:
- [Exact acceptance criteria]
- Run: [targeted verification command]

Return:
1. Root cause explanation (1–3 sentences)
2. Summary of changes by file
3. Verification command run and exact pass/fail result
```
