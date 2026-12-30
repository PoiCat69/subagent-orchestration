---
name: subagent-orchestration
description: >-
  Universal playbook for delegating work to subagents across Antigravity,
  Claude Code, and OpenAI Codex. Defaults subagents to lesser (faster, cheaper)
  models with explicit escalation rules, enforces workspace isolation for
  parallel edits, defines self-contained prompt contracts, and covers
  multi-turn handoffs, verification, and safe cleanup. Use when breaking
  complex tasks across subagents, running parallel codebase exploration or
  edits, or coordinating specialist worker roles.
---

# Subagent Orchestration

Delegate bounded subtasks to cost-efficient specialist subagents so the parent session stays focused on architecture, synthesis, and final verification—without burning flagship model budget or causing workspace collisions.

## 1. Core Policy: Lesser Model by Default

Treat the **parent agent** as the architect and synthesizer, and **subagents** as fast, scoped workers. Always pick the **lightest model tier** that can reliably finish the subtask rather than blindly inheriting the parent's flagship model (unless the user explicitly asks for a specific model).

| Tier | Best For | Antigravity | Claude Code | OpenAI Codex |
| :--- | :--- | :--- | :--- | :--- |
| **Tier 1 — Lightweight (DEFAULT)** | Codebase exploration, search, log/doc reading, mechanical edits, targeted test runs, first-pass reviews, UI/browser flows, parallel fan-outs | `flash` (or `flash_lite` for trivial/high-volume) | `haiku` | Lightweight/mini model + `low`/`medium` reasoning effort |
| **Tier 2 — Mid-Tier (Selective)** | Multi-file feature work, non-trivial test authoring, nuanced bug fixes where Tier 1 would miss edge cases | `flash` (or `inherit` if parent is mid-tier) | `sonnet` (when parent is Opus) | Lightweight/mid coding model + `medium` reasoning effort |
| **Tier 3 — Flagship (Escalation Only)** | Deep architectural tradeoffs, subtle concurrency/security audits, complex cross-cutting refactors, or retries after Tier 1/2 stalls | `pro` (or `inherit` if parent is flagship) | `opus` (or inherit when parent is Opus) | Flagship model + `high` reasoning effort |

**Escalation rule:** Start on **Tier 1**. If a single subtask hits a reasoning ceiling or misses edge cases, escalate **only that subtask** to Tier 2 or Tier 3 and pass along the Tier 1 findings so work is not repeated. Never upgrade an entire parallel batch preemptively.

## 2. When to Delegate vs. Do Directly

| Approach | Use When |
| :--- | :--- |
| **Do directly** | Trivial 1–2 file lookups/edits or tightly coupled sequential steps. |
| **Delegate to subagents** | Noisy exploration/audits that would bloat parent context, parallel independent workstreams (2–6 workers), isolated specialist checks, or UI/browser tasks. |
| **Batch / code-driven workflow** | Deterministic fan-outs or staged pipelines over dozens of files/items (when the platform provides workflow scripting). |

## 3. Cross-Platform Quick Mapping

| Operation | Antigravity | Claude Code | OpenAI Codex |
| :--- | :--- | :--- | :--- |
| **Spawn subagent** | `invoke_subagent` | `Agent` tool (`Task`) | Subagent spawn (`spawn_agent` / built-in `explorer`, `worker`) |
| **Custom specialist** | `define_subagent` | `.claude/agents/*.md` (`~/.claude/agents/`) | `.codex/agents/*.toml` (`~/.codex/agents/`) |
| **Set lesser model** | `Model: "flash"` / `"flash_lite"` | `model: "haiku"` / `"sonnet"` (or `CLAUDE_CODE_SUBAGENT_MODEL`) | Agent TOML `model` + `model_reasoning_effort` |
| **Isolate parallel writers** | `Workspace: "share"` or `"branch"` | `isolation: "worktree"` | Isolated git worktree / sandbox per worker |
| **Multi-turn follow-up** | `send_message` | Resume/message existing agent session | Send input to active subagent thread |
| **Inspect / clean up** | `manage_subagents` (`list`, `kill`, `kill_all`) | Auto-cleaned worktree (if clean) / manage background agent | `/subagents` / close finished threads |

See [Platform Adapters (Antigravity, Claude Code, Codex)](./references/platform-adapters.md) for exact parameters, config schemas, and install paths.

## 4. Role Scoping & Workspace Isolation

- Give every subagent a **distinct role label** (2–5 words) and **least-privilege permissions** (read-only for researchers/reviewers; write access only for implementers).
- **Read-only** subagents and a **single sequential writer** can share the parent workspace (`inherit`).
- **Concurrent writers** MUST use **isolated workspaces** (`share`/`branch` in Antigravity, `worktree` in Claude Code/Codex) **and** non-overlapping file ownership boundaries. Keep shared configs, lockfiles, and barrel exports under parent ownership.
- Launch independent subagents **in parallel in a single turn**. Wait reactively for completion notifications—do not poll in a loop or sleep.

## 5. The Self-Contained Prompt Contract

Subagents start with a fresh context and **zero visibility** into the parent conversation. Every delegated prompt must include:

1. **Objective & exact scope**: Target paths, symbols, constraints, and explicit non-goals.
2. **Ownership boundary**: Exact files/modules owned; forbid editing shared configs, lockfiles, or sibling files.
3. **Context & conventions**: Critical repo rules, tool hints, or caveats (subagents may not inherit parent rules or MCP tools).
4. **Verification requirement**: Exact fast targeted check to run; note that the parent runs full integration verification.
5. **Output contract**: Concise structured report (`file:line` references, verification command + result, blockers/assumptions).

## 6. Handoffs, Integration & Cleanup

- **Multi-turn continuation**: Resume an existing subagent to answer blockers or iterate—do not spawn a duplicate for the same scope.
- **Channel discipline**: Never use agent-to-agent messaging to address the end user.
- **Integrate before cleanup**: Inspect and merge/apply edits from isolated workspaces (`share`, `branch`, or git worktrees) into the parent workspace **before** killing the subagent or removing its worktree.
- **Integrated verification**: Run cross-module tests/typechecks/builds in the parent workspace after merging parallel outputs.
- **Keep stateful sessions warm**: Leave idle reusable sessions (such as browser subagents) alive when follow-ups are likely.

## 7. Common Pitfalls

- Defaulting subagents to the expensive flagship model for simple searches, logs, or mechanical work.
- Polling status in a loop instead of waiting for completion notifications.
- Sending vague prompts that assume unspoken parent history ("fix the bug we just discussed").
- Letting two concurrent writers edit the same working tree or overlapping files.
- Killing/deleting an isolated workspace before integrating its changes.
- Skipping parent-level integration verification after merging parallel edits.

## References

- [Platform Adapters (Antigravity, Claude Code, Codex)](./references/platform-adapters.md)
- [Prompt & Specialist Templates](./references/prompt-templates.md)
- [Workspace Isolation & Lifecycle Guide](./references/workspace-and-lifecycle.md)
