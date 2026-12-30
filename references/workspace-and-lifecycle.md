# Workspace Isolation & Lifecycle Guide

Universal rules for isolating parallel edits, integrating results safely, cleaning up workers, and escalating failed lightweight tasks across **Antigravity**, **Claude Code**, and **OpenAI Codex**.

---

## 1. Choosing Workspace Isolation

```text
Will this subagent edit files or run mutating builds?
├─ No (read-only research, review, audit) ──────────► Shared (inherit)
└─ Yes
   ├─ Is it the ONLY writer right now?
   │  └─ Yes (sequential single worker) ────────────► Shared (inherit)
   └─ No (parallel writers or risky experiment)
      ├─ Needs isolated working copy sharing repo
      │  history/storage (standard parallel edits) ─► Isolated worktree / share
      └─ Needs full isolated clone/branch or
         independent git state / risky spike ───────► Full branch / clone
```

| Mode | Antigravity | Claude Code | Codex | Trade-off |
| :--- | :--- | :--- | :--- | :--- |
| **Shared** | `Workspace: "inherit"` | Default (no `isolation`) | Default shared workspace | Zero copy overhead; unsafe for concurrent writers. |
| **Isolated worktree** | `Workspace: "share"` | `isolation: "worktree"` | Git worktree per worker | Parallel-safe working copy sharing repo history; integrate before cleanup. |
| **Full branch / clone** | `Workspace: "branch"` | Separate clone/branch | Separate clone/branch | Strongest isolation for risky spikes; highest setup cost; integrate before cleanup. |

---

## 2. Parallel Fan-Out & Synthesis Workflow

1. **Partition non-overlapping scopes**: Assign each writer distinct files/directories. Keep shared entry points, barrel exports, lockfiles, and migrations under **parent** ownership (or one designated worker).
2. **Pick the lesser model first**: Default every independent subtask to **Tier 1 (Lightweight/Fast)**. Only assign Tier 2 to specific subtasks whose logic clearly warrants it.
3. **Launch in one batch**: Dispatch all independent subagents in parallel in a single turn with distinct role labels and explicit isolation modes.
4. **Wait reactively**: Do any independent parent work, then end your turn and wait for completion notifications. Never poll status in a loop or run shell `sleep`.
5. **Resolve blockers inline**: If a worker pauses with a question, reply to the **same** subagent session/ID (ask the user first if it requires a product preference, credential, or destructive choice).
6. **Audit every output**: Wait until sibling workers report back. Verify each worker stayed inside its assigned ownership boundary and check its targeted test result.
7. **Integrate isolated edits**: Inspect diffs and merge/apply changes from isolated worktrees, `share`, or `branch` workspaces into the parent workspace.
8. **Run parent-level integration verification**: Execute the combined test suite, typecheck, or build in the parent workspace—individual worker checks do not catch cross-module regressions.
9. **Clean up finished non-reusable workers**: Terminate workers / remove temporary worktrees only **after** verifying their edits are safely in the parent workspace.

---

## 3. Safe Pre-Cleanup Checklist

Closing/killing a worker or removing a temporary worktree can **permanently delete unintegrated changes** and terminate descendant workers (for example, `manage_subagents(Action="kill")` in Antigravity deletes `share`/`branch` workspaces and descendants).

Before cleaning up any writer:
- [ ] Confirmed the worker sent its final completion summary.
- [ ] Inspected its diff and confirmed **all wanted edits are integrated** into the parent workspace.
- [ ] Confirmed no descendant workers still hold unintegrated edits.
- [ ] Confirmed this is **not** a reusable stateful session (such as a browser subagent) that may get a follow-up task.

| Cleanup Action | Use When |
| :--- | :--- |
| **Kill / close specific worker** | A finished non-browser worker whose edits are integrated, or a runaway worker being abandoned. |
| **Kill all / close all** | All work is integrated and no idle stateful session (e.g., browser) needs to stay warm. |
| **Leave idle** | Completed or paused stateful sessions (e.g., browser tabs) or any worker you plan to resume via follow-up message. |

*(Audit active sessions with `manage_subagents(Action="list")` in Antigravity or `/subagents` in Codex only before cleanup or if you lost track of an ID—never to poll.)*

---

## 4. Failure, Drift & Model Escalation Recovery

| Situation | Recovery Action |
| :--- | :--- |
| **Tier 1 model stalls or misses edge cases** | Do **not** upgrade the whole batch. Escalate **only that subtask** to Tier 2 (or Tier 3 if complex), using the escalation template in [prompt-templates.md](./prompt-templates.md) to pass along already-verified facts so discovery is not repeated. |
| **Worker reports a blocker or missing decision** | Answer via follow-up message to the same subagent if the repo/plan answers it. If it needs user input (preference, auth, login), ask the user first, then resume that worker. |
| **Worker drifts outside its ownership boundary** | Send a corrective follow-up instructing it to revert out-of-scope edits. If drift is severe, salvage any good changes, clean up the worker, and re-invoke with a narrower boundary. |
| **Parallel workers produce conflicting edits** | Do **not** blindly overwrite one with the other. Read both diffs and summaries, resolve deliberately in the parent workspace, and re-run integrated verification. |
| **Worker hits a tool or permission error** | Check whether write tools, MCP tools, or network access were disabled for that role (e.g., read-only sandbox). Handle that step in the parent or re-delegate with the minimal needed permission. |
| **Browser subagent claims completion or block** | On Antigravity, cross-check against `BROWSER_HOST_FACTS` before presenting visited sites, screenshots, or outcomes as verified. |
