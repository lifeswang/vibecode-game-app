# Agent Teams — Master Reference Guide

Source: https://code.claude.com/docs/en/agent-teams (fetched 2026-11-14). Agent teams are **experimental**; re-check the source page when behavior seems off, since version-specific details change often.

Purpose: a working reference for designing and running effective agent teams in this project. Read the **Playbook** and **Prompt templates** sections first; the rest is lookup material.

---

## 1. TL;DR

- One session is the **lead**; **teammates** are separate Claude Code sessions with their own context windows. They message each other directly and share a task list.
- Enable with `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1` (shell env or `settings.json` `env` block). Already set in this repo's `.claude/settings.json` and `~/.claude/settings.json`.
- Teams are created by **natural language**: describe the task, the roles, and (optionally) names and models.
- Costly: every teammate is a full Claude instance. Use only when parallel exploration or inter-agent discussion adds real value.
- Best defaults: **3–5 teammates**, **5–6 tasks per teammate**, **each teammate owns distinct files**, start with research/review before parallel implementation.

---

## 2. When to use what

| Situation | Use |
| :- | :- |
| Quick focused helper, only the result matters | **Subagent** |
| Sequential work, same-file edits, many dependencies | **Single session** |
| Parallel exploration, teammates must share/challenge findings | **Agent team** |
| Own sessions you drive yourself, passing findings between them | Cross-session messaging |
| Manual parallel sessions without coordination | Git worktrees |

### Subagents vs agent teams

| | Subagents | Agent teams |
| :- | :- | :- |
| Context | Own window; result returns to caller | Own window; fully independent |
| Communication | Report to caller (named subagents can also message each other) | Teammates message each other directly |
| Coordination | Main agent manages everything | Self-coordination + shared task list |
| Best for | Focused tasks | Complex work needing discussion/collaboration |
| Token cost | Lower (results summarized) | Higher (each teammate is a separate instance) |

### Strongest team use cases

1. **Research and review**: parallel investigators with different lenses, then cross-challenge.
2. **New modules/features**: each teammate owns a separate piece.
3. **Debugging with competing hypotheses**: adversarial parallel theories beat anchoring on the first plausible one.
4. **Cross-layer work**: frontend / backend / tests each owned by a different teammate.

### Poor fits

Sequential tasks, same-file edits, tightly dependent work, routine tasks (single session is cheaper).

---

## 3. Enabling and disabling

```json
{
  "env": {
    "CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS": "1"
  }
}
```

- Set to `"0"` to turn off. Settings-file `env` changes are reapplied to a running session on save, and the variable is reread on each subagent spawn (no restart needed to turn it off).
- Precedence: user `settings.json` `0` overrides a shell export. Project settings, local settings, `--settings`, and managed settings apply after user settings; an `env` `1` in any of those wins.
- **Side effect of enabling**: Claude may name subagents on its own, and **a named subagent launches as a teammate** while teams are enabled, so teams can form without being asked. No confirmation prompt for the launch.
- **Non-interactive (`-p`, Agent SDK)**: Claude does not spawn teammates; named subagents run as ordinary subagents.
- Claude sometimes uses subagents when you wanted a team. The agent panel shows both, so it doesn't confirm a team formed. If that happens, re-ask and **explicitly request an agent team**.

---

## 4. Architecture

| Component | Role |
| :- | :- |
| Team lead | Main session; spawns teammates, coordinates |
| Teammates | Separate Claude Code instances working assigned tasks |
| Task list | Shared work items teammates claim and complete |
| Mailbox | Inter-agent messaging |

Storage (auto-generated; **don't hand-edit or pre-author**):

- Team config: `~/.claude/teams/{team-name}/config.json` (removed when session ends). Contains `members` (name, agent ID, agent type; lead is `team-lead`). Holds runtime state such as session IDs and tmux pane IDs. Teammates can read it to discover each other.
- Mailboxes: `~/.claude/teams/{team-name}/inboxes/{agent-name}.json`. Invalid entries are reported and removed; valid ones still delivered. A message counts as sent only when the mailbox write succeeds.
- Task list: `~/.claude/tasks/{team-name}/` (**stays on disk** after session; retention governed by `cleanupPeriodDays`).
- `{team-name}` = `session-` + first 8 chars of the session ID.
- No project-level team config exists. `.claude/teams/teams.json` in a project is **not** recognized. Define reusable roles with **subagent definitions** instead.

Dependencies: completing a task automatically unblocks dependents. Task claiming uses file locking to avoid races.

Agents **without the Task tools** coordinate through messages only (no shared list).

---

## 5. Starting and controlling a team

### Starting

Describe the task and roles in plain language. Good example (independent roles, no waiting on each other):

```text
I'm designing a CLI tool that helps developers track TODO comments across
their codebase. Spawn three teammates to explore this from different angles:
one on UX, one on technical architecture, one playing devil's advocate.
```

### Agent panel (in-process UI)

- **Up/Down**: select a teammate
- **Enter**: open its transcript and message it directly
- **Esc**: clear selection; while viewing a teammate, Esc **interrupts its current turn**
- **x** on a selected teammate: stop it
- **Ctrl+T**: toggle task list
- Idle rows hide 30s after the whole panel goes idle (teammates keep running, reappear on next turn). More than 3 idle collapse into an `N idle agents` row (Enter expands, Esc collapses). Message a hidden teammate by name to bring it back.

### Display modes

- **In-process** (default): all teammates in your terminal; works anywhere.
- **Split panes**: each teammate in its own pane; needs **tmux** or **iTerm2 + `it2` CLI** (enable iTerm2 > Settings > General > Magic > Enable Python API). tmux is best on macOS; `tmux -CC` in iTerm2 is the suggested entry.

`teammateMode` setting (`~/.claude/settings.json`): `"auto"` | `"tmux"` | `"iterm2"` | `"in-process"`.

- `"auto"`: split panes if running inside tmux/iTerm2, else in-process.
- `"tmux"` outside tmux/iTerm2: opens a separate tmux session; run the command from the `View teammates` line in a second terminal.
- `"iterm2"`: force iTerm2 panes (needs `it2` set up).
- Per session: `claude --teammate-mode auto` (experimental, not in `--help`).

### Specifying teammates and models

```text
Spawn 4 teammates to refactor these modules in parallel. Use Sonnet for
each teammate.
```

Model precedence (first that applies):
1. Model named in your spawn prompt
2. Subagent definition's `model` (`inherit` = lead's model)
3. `CLAUDE_CODE_SUBAGENT_MODEL` (if not `inherit`)
4. Lead's current model

- `CLAUDE_CODE_SUBAGENT_MODEL_FORCE=1` (v2.1.257+): skips sources 1–2; every teammate uses `CLAUDE_CODE_SUBAGENT_MODEL` (or lead's model).
- `teammateDefaultModel` was **removed** (v2.1.234); name the model in the prompt.
- Org `availableModels` allowlist is enforced; blocked values get substituted (family alias → newest permitted version on Anthropic API; otherwise lead's model).
- A teammate's model and fast mode are **fixed at spawn**. Teammates on the lead's model inherit its effort level.

### Naming

The lead names teammates at spawn; any teammate can message any other by name. **Tell the lead what to call each teammate** for predictable names you can reference later. To reach everyone, send one message per recipient.

### Plan-before-implement

Put the **lead in plan mode first**, then ask for the teammate:

```text
Spawn an architect teammate to refactor the authentication module.
```

- Teammate stays in plan mode until its plan is ready, then sends a plan approval request to the lead.
- If you haven't changed that teammate's permission mode, Claude Code **auto-approves** the plan on arrival (lead doesn't review).
- If you put a running in-process teammate in plan mode via Shift+Tab, the **lead reviews** that plan (approve or send back).
- After approval the teammate leaves plan mode and gets the lead's current permission mode (Manual if lead is in plan mode).

### Talking to teammates

- In-process: select + Enter, then type. Plain text and skills go to the teammate; built-in commands go to the lead.
- `/compact`, `/clear`, `/rewind` act on the **lead's** conversation (confirmation asked). `/model` and `/fast` don't run from the teammate view.
- Split panes: click into the pane.

### Tasks

States: pending, in progress, completed; tasks can be blocked by dependencies (teammates won't self-claim blocked tasks; you or the lead can still assign them).

- **Lead assigns**: tell the lead which task goes to whom.
- **Self-claim**: after finishing, a teammate takes the next unassigned, unblocked task.

### Shutdown

```text
Ask the researcher teammate to shut down
```

Lead sends a shutdown request; teammate approves (graceful exit) or rejects with an explanation. Teammates finish their current request/tool call first (can be slow). Team directories are cleaned up automatically at session end (task list stays, see Architecture).

### Quality-gate hooks

| Hook | Fires | Exit code 2 does |
| :- | :- | :- |
| `TeammateIdle` | Teammate about to go idle | Sends feedback, keeps it working |
| `TaskCreated` | Task being created | Blocks creation, sends feedback |
| `TaskCompleted` | Task being marked complete | Blocks completion, sends feedback |

---

## 6. Subagent definitions as reusable teammate roles

Define a role once (e.g. `security-reviewer`, `test-runner`) in project/user/managed/plugin subagent scope (e.g. `.claude/agents/`), then reuse as a subagent or teammate:

```text
Spawn a teammate using the security-reviewer agent type to audit the auth module.
```

What applies to the teammate:

| Field | Behavior |
| :- | :- |
| `tools` | Limits teammate to listed tools. In-process: `SendMessage` (+ `TaskCreate/Get/List/Update` where Task tools exist) added automatically |
| `model` | Used in either mode if the spawn prompt doesn't name one |
| `disallowedTools` | In-process: removed from set (`SendMessage` and Task tools stay) |
| `effort` | In-process only |
| `autoCompactWindow` | In-process only (v2.1.296+); split-pane ignores |
| Body | In-process: **appended** to default system prompt. Split-pane: **replaces** default system prompt |
| `skills` | **Not applied** in either mode (teammate loads skills from project/user settings) |
| `mcpServers` | Split-pane: applied. In-process: ignored (loads from project/user settings) |

Resuming a stopped in-process teammate by messaging it restores its saved conversation. Project-level definitions (`.claude/agents/` or `--add-dir`) are re-applied only if the folder containing the agent file is **trusted** (trusting a parent folder doesn't count); otherwise it returns with only the baseline tools.

---

## 7. Permissions

- Teammates **start in the lead's permission mode**; you **can't set per-teammate modes at spawn**. If the lead uses `--dangerously-skip-permissions`/`bypassPermissions`, so do teammates. If the lead is in `dontAsk`, teammates start in Manual.
- Change a running teammate: Shift+Tab (in its pane for split-pane; while viewing it for in-process).
- In-process teammates in no plan mode **follow the lead's mode** when the lead is in `acceptEdits`, `auto`, or `bypassPermissions` (even if the teammate's bar says Manual). To make one ask before editing, switch the lead to Manual too.
- In-process teammates run under the lead's live allow/deny rules (`--disallowedTools`, `--tools`, `--allowedTools` all apply).
- Split-pane: `--disallowedTools` / `--tools` are passed (v2.1.309+); **`--allowedTools` is NOT passed**. Pre-approve via `permissions.allow` in `--settings`, e.g. `claude --settings '{"permissions":{"allow":["Bash(npm *)"]}}'`.
- Teammate permission prompts appear **in the lead session**; approve there. Plans don't need your approval.
- Messages between agents are tagged as from another Claude session: a teammate **cannot approve a prompt or grant consent on your behalf**, and can't relay a denied action to another teammate to bypass the check. In auto mode, the classifier treats relayed approval claims as untrusted and reviews every inter-agent message before delivery.

---

## 8. Context, communication, cost

- Each teammate loads CLAUDE.md, MCP servers, and skills like a normal session (respects `--setting-sources` from v2.1.281). It receives the **spawn prompt only**; **the lead's conversation history does not carry over**.
- Messages are delivered automatically (no polling). Idle teammates notify the lead with their final answer; a teammate ending on an API error notifies the lead with the error text. A message wakes an in-process teammate waiting to retry a failed API request.
- Token use scales roughly linearly with active teammates. See https://code.claude.com/docs/en/costs.md#agent-team-token-costs.
- In-process teammate prompt cache TTL is **5 minutes** by default (even on subscriptions). Set `subagentPromptCacheTtl` to `1h` to keep an hour (1h cache writes cost more).

---

## 9. Playbook: building effective teams

### Design checklist

1. **Is a team justified?** Parallel, independent, discussion-worthy? If not, use a subagent or one session.
2. **Pick distinct lenses or file ownership.** Overlap wastes tokens; shared files cause overwrites.
3. **Size**: 3–5 teammates. "Three focused teammates often outperform five scattered ones." 15 independent tasks → start with 3.
4. **Task granularity**: self-contained deliverable (a function, a test file, a review). Too small = overhead; too large = long unchecked drift. Aim for **5–6 tasks per teammate**; ask the lead to split if it makes too few.
5. **Name teammates** in the spawn instruction.
6. **Give full context in each spawn prompt**: paths, constraints, stack details, expected output format, severity scheme. Don't assume they know the conversation.
7. **Pre-approve common permissions** before spawning to cut prompt friction.
8. **Pick models deliberately** in the prompt (e.g. cheaper model for mechanical refactors).
9. **Add gates** for risky work: plan mode on the lead, `TaskCompleted` / `TeammateIdle` hooks.
10. **Monitor and steer.** Check in, redirect, synthesize progressively. Don't leave teams unattended for long.

### Recommended progression

1. Research / review / investigation teams (no code writing).
2. Competing-hypothesis debugging.
3. Parallel implementation with **strict file ownership**.

### Common failure modes and fixes

| Symptom | Fix |
| :- | :- |
| Claude used subagents, not a team | Re-ask, explicitly say "agent team" / "teammates" |
| Lead starts doing teammates' work | "Wait for your teammates to complete their tasks before proceeding" |
| Lead declares done too early | Tell it to keep going |
| Teammate stopped after an error | Open its transcript; give instructions or spawn a replacement |
| Task stuck / dependents blocked | Check if work is done; update status manually or have lead nudge the teammate |
| Too many permission prompts | Pre-approve rules in permission settings; use `--settings` allow rules for split-pane |
| Teammates missing from panel | Idle rows hide; message by name. Check task complexity warranted a team; for split panes check `which tmux` / `it2` + Python API |
| Two teammates clobbered a file | Re-split work by file ownership |
| Lead messages teammates that no longer exist after `/resume` | Tell the lead to spawn new teammates |
| Orphaned tmux session | `tmux ls` then `tmux kill-session -t <session-name>` |

---

## 10. Prompt templates

### Parallel code review (distinct lenses)

```text
Spawn three teammates to review PR #142:
- One focused on security implications
- One checking performance impact
- One validating test coverage
Have them each review and report findings.
```

### Adversarial debugging

```text
Users report the app exits after one message instead of staying connected.
Spawn 5 agent teammates to investigate different hypotheses. Have them talk to
each other to try to disprove each other's theories, like a scientific
debate. Update the findings doc with whatever consensus emerges.
```

Why it works: sequential investigation anchors on the first theory; independent investigators trying to disprove each other leave the surviving theory far more likely to be the real root cause.

### Context-rich single teammate

```text
Spawn a security reviewer teammate with the prompt: "Review the authentication module
at src/auth/ for security vulnerabilities. Focus on token handling, session
management, and input validation. The app uses JWT tokens stored in
httpOnly cookies. Report any issues with severity ratings."
```

### Parallel implementation with ownership (adapt)

```text
Agent team: spawn 3 teammates named "ui", "logic", "tests". Use Sonnet.
- ui owns src/components/** only
- logic owns src/game/** only
- tests owns tests/** only and must not edit source files
Create 5-6 tasks per teammate. No two teammates may edit the same file.
Wait for all teammates to finish before you synthesize.
```

### Plan-gated work

```text
(lead in plan mode) Spawn an architect teammate to refactor the authentication module.
```

---

## 11. Limitations (experimental)

- No session resumption for in-process teammates (`/resume`, `/rewind` don't restore them).
- Task status can lag (teammates forget to mark completed).
- Shutdown can be slow.
- **One team per session**; can't create extra named teams or share across sessions.
- **No nested teams**: teammates can't spawn teammates.
- In-process teammates can't run background subagents (`background: true` definitions error; `run_in_background` fails or runs foreground).
- Lead is fixed for the session's lifetime.
- No per-teammate permission modes at spawn.
- Split panes need tmux or iTerm2.

---

## 12. Related docs

- Subagents: https://code.claude.com/docs/en/sub-agents.md
- Cross-session messaging: https://code.claude.com/docs/en/cross-session-messaging.md
- Hooks (`TeammateIdle`, `TaskCreated`, `TaskCompleted`): https://code.claude.com/docs/en/hooks.md
- Permission modes: https://code.claude.com/docs/en/permission-modes.md
- Costs: https://code.claude.com/docs/en/costs.md#agent-team-token-costs
- Git worktrees: https://code.claude.com/docs/en/worktrees.md
- Full docs index: https://code.claude.com/docs/llms.txt
