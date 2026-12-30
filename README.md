# subagent-orchestration

Universal agent skill for orchestrating subagents across **Antigravity**, **Claude Code**, and **OpenAI Codex**. It defaults subagents to **lesser (faster, cheaper) models** with explicit escalation rules, enforces workspace isolation for parallel edits, defines self-contained prompt contracts, and covers multi-turn handoffs, verification, and safe cleanup.

## Structure

- [SKILL.md](./SKILL.md) — Main tool-agnostic orchestration playbook
- [references/platform-adapters.md](./references/platform-adapters.md) — Platform mappings, custom agent configs, and install paths
- [references/prompt-templates.md](./references/prompt-templates.md) — Copy-ready specialist, task, follow-up, and escalation templates
- [references/workspace-and-lifecycle.md](./references/workspace-and-lifecycle.md) — Isolation matrix, parallel fan-out workflow, cleanup checklist, and failure recovery

## Installation

Clone or copy this directory into your tool's skills folder:

| Tool | Global Path | Project Path |
| :--- | :--- | :--- |
| **Antigravity** | `~/.gemini/config/skills/subagent-orchestration` | `.agents/skills/subagent-orchestration` |
| **Claude Code** | `~/.claude/skills/subagent-orchestration` | `.claude/skills/subagent-orchestration` |
| **OpenAI Codex** | `~/.agents/skills/subagent-orchestration` (or `~/.codex/skills/subagent-orchestration`) | `.agents/skills/subagent-orchestration` |

### Quick Clone Example

```bash
# Shared across Antigravity & Codex (project-level)
git clone https://github.com/PoiCat69/subagent-orchestration.git .agents/skills/subagent-orchestration

# Claude Code (global example)
git clone https://github.com/PoiCat69/subagent-orchestration.git ~/.claude/skills/subagent-orchestration
```

For sharing one copy across all three tools in the same repository, place it in `.agents/skills/subagent-orchestration/` and symlink (or copy) `.claude/skills/subagent-orchestration/` to it.
