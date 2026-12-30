# Platform Adapters (Antigravity, Claude Code, Codex)

Use this reference to translate the universal rules in [SKILL.md](../SKILL.md) into the exact tools, model settings, workspace isolation flags, and install paths for your runtime.

---

## 1. Antigravity

- **Tools**: `define_subagent`, `invoke_subagent`, `send_message`, `manage_subagents`.
- **Built-in `TypeName`s**:
  - `research` — read-only sandbox, **no network access**. Broad codebase surveys, multi-file investigation, log/doc synthesis.
  - `browser` — live/JS-rendered web UI workflows. Default `Model: "flash"`, pass exact user identifiers verbatim, stage files in `<Artifact Directory>/browser_sandbox/{uploads,references}/`, verify claims against `BROWSER_HOST_FACTS`, and leave idle when done.
  - `self` — full parent capabilities in a fresh conversation context.
  - `image-generator` — generates or edits images from a brief; returns saved paths.
- **Lesser-model routing**:
  - **Tier 1 (default)**: `Model: "flash"` (or `Model: "flash_lite"` for trivial/high-volume extraction or checks).
  - **Tier 2**: `Model: "flash"` (or `"inherit"` when the parent is already a mid-tier model).
  - **Tier 3 (escalation only)**: `Model: "pro"` (or `"inherit"` if the parent is flagship).
- **Least-privilege `define_subagent` flags** (all default to `false`):
  - `EnableWriteTools: false` for read-only reviewers/researchers; `true` only for implementers.
  - `EnableMCPTools: true` only when external MCP tools are required.
  - `EnableSubagentTools: true` only when the specialist must spawn helpers.
- **Workspace isolation**:
  - `inherit` (default) for read-only tasks or a single sequential writer.
  - `share` for concurrent parallel writers (isolated working copy sharing parent repo storage).
  - `branch` for full isolated clone/branch on risky experiments.
  - **Important**: `manage_subagents(Action="kill")` terminates the subagent **and its descendants** and **deletes its `share`/`branch` workspace**. Always integrate edits first.
- **Guardrail**: Do **not** start or inspect `swarm` unless the user explicitly invoked `/swarm`.
- **Install paths**:
  - Global: `~/.gemini/config/skills/subagent-orchestration/`
  - Project: `.agents/skills/subagent-orchestration/`

---

## 2. Claude Code

- **Tool**: `Agent` tool (also referred to as `Task` in older versions), invoking built-in subagents (read-only explorer, general-purpose) or custom agents from `.claude/agents/` / `~/.claude/agents/`.
- **Lesser-model routing**:
  - **Tier 1 (default)**: `model: "haiku"` for exploration, grep/scans, log reading, first-pass reviews, and mechanical edits.
  - **Tier 2**: `model: "sonnet"` for multi-file feature implementation when the parent session is Opus.
  - **Tier 3 (escalation only)**: `model: "opus"` (or omit `model` to inherit Opus) only for deep reasoning or retries.
  - **Optional global pin (env vars)**:
    ```bash
    export CLAUDE_CODE_SUBAGENT_MODEL=haiku
    # Optional: enforce even when a call omits/requests another model
    export CLAUDE_CODE_SUBAGENT_MODEL_FORCE=1
    ```
- **Custom agent definition example** (`.claude/agents/code-reviewer.md`):
  ```markdown
  ---
  name: code-reviewer
  description: Read-only specialist for first-pass diff and regression reviews.
  model: haiku
  tools: Read, Grep, Glob
  ---

  You are a read-only code reviewer. Do not modify files. Inspect the requested
  scope carefully and report actionable findings ordered by severity with
  exact file:line references and the smallest clean fix.
  ```
  For a parallel writer, add write tools and `isolation: worktree`:
  ```yaml
  model: sonnet # or haiku for mechanical edits
  tools: Read, Edit, Write, Bash, Grep, Glob
  isolation: worktree
  ```
- **Workspace isolation**: `isolation: worktree` provisions a temporary git worktree (separate directory sharing the repo's history). If the subagent makes no changes, the worktree is cleaned up automatically; otherwise merge/apply its changes before discarding.
- **Install paths**:
  - Global: `~/.claude/skills/subagent-orchestration/`
  - Project: `.claude/skills/subagent-orchestration/`

---

## 3. OpenAI Codex

- **Subagent roles & concurrency**:
  - Built-in roles: `explorer` (read-only search), `worker` (implementation), `default`.
  - Custom role definitions live in `.codex/agents/<name>.toml` (project) or `~/.codex/agents/<name>.toml` (global).
  - Global limits live in `~/.codex/config.toml` or `.codex/config.toml`:
    ```toml
    [agents]
    max_threads = 4
    max_depth = 1
    ```
- **Lesser-model routing**:
  - Always pair **both** a smaller/faster `model` alias available in your Codex configuration **and** an appropriate `model_reasoning_effort`:
    - **Tier 1 (default)**: lightweight/mini model + `model_reasoning_effort = "low"` (or `"medium"`).
    - **Tier 2**: lightweight/mid coding model + `model_reasoning_effort = "medium"`.
    - **Tier 3 (escalation only)**: flagship model + `model_reasoning_effort = "high"`.
  - Note: Exact model IDs vary by Codex release/provider proxy, so configure your account's current lightweight alias in the TOML below rather than hardcoding a single vendor version across teams.
- **Custom agent definition example** (`.codex/agents/fast_explorer.toml`):
  ```toml
  name = "fast_explorer"
  description = "Lightweight read-only explorer for codebase mapping, search, and log synthesis."
  model = "<your-lightweight-model-alias>"
  model_reasoning_effort = "low"
  sandbox_mode = "workspace-read-only"
  instructions = """
  You are a read-only codebase explorer. Do not edit files. Trace the requested
  paths and symbols, then return a concise report with exact file:line ranges,
  control/data flow, relevant tests, and open risks.
  """
  ```
- **Workspace isolation & inspection**:
  - For concurrent writers, assign non-overlapping file ownership boundaries or run each writer in an isolated git worktree/sandbox.
  - Inspect and switch between active subagent threads using `/subagents`.
- **Install paths**:
  - Global: `~/.agents/skills/subagent-orchestration/` (or `~/.codex/skills/subagent-orchestration/`)
  - Project: `.agents/skills/subagent-orchestration/`

---

## 4. Shared Project Installation Tip

To share one copy of this skill across all three tools in a repository:

1. Place the skill directory at `.agents/skills/subagent-orchestration/` — **Antigravity** and **Codex** both discover `.agents/skills/` automatically.
2. Symlink (or copy) `.claude/skills/subagent-orchestration/` to `.agents/skills/subagent-orchestration/` so **Claude Code** loads the exact same files with zero drift.
