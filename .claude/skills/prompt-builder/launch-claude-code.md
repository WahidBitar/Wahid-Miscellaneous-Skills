# Launching in Claude Code

Checked on 2026-12-22 against the docs for version 2.1.355. This changes quickly. If something here does not match what the user sees, trust the linked page and tell the user.

## Options

| Option | How to start | Limits to know |
| :- | :- | :- |
| Normal session | Paste the prompt | Cheapest. Every extra agent adds its own token cost |
| Plan mode | Mode selector in the desktop app; `claude --permission-mode plan` in a terminal | Stops for approval, so not for unattended runs |
| [Goal](https://code.claude.com/docs/en/goal.md) | `/goal` at the very start of the message | 4,000 characters (8,000 from 2.1.354). One goal per session. No built-in limit on turns, so end with one, such as "stop after 20 turns". A separate model judges it from the conversation only, so the agent must show its evidence. Works in the terminal and the desktop app |
| [Workflow](https://code.claude.com/docs/en/workflows.md) | "Use a workflow to ..." in the prompt, or the keyword `ultracode` typed by the user | Can run hundreds of agents, but aims for fewer than 10 unless the prompt asks for more. No questions to the user during a run; for approval between stages, use one workflow for each stage. The first launch asks for approval, even in auto mode. On Pro, turn workflows on in `/config` |
| [Ultracode for the session](https://code.claude.com/docs/en/workflows.md#let-claude-decide-with-ultracode) | `/effort ultracode`, off with `/effort ultracode off` | A switch, not an effort level. Claude then plans workflows for every substantial task, so it reaches the plan limits faster |
| [Subagents](https://code.claude.com/docs/en/sub-agents.md) | Ask in the prompt: "use subagents to ..." | They report back to the main agent and normally do not talk to each other. For parallel edits, give each its own files, or add "use worktrees for your agents". Those worktrees start from the default branch on the remote, so they miss local commits unless `worktree.baseRef` is `head` |
| [Agent team](https://code.claude.com/docs/en/agent-teams.md) | Ask in the prompt: "spawn 3 teammates: ..." with a role and separate files for each | Experimental. Terminal only, not the desktop app or `claude -p`. Needs `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1`. Start with 3 to 5 teammates. Each is a full Claude session, so cost grows with the team. They share one working folder. In the desktop app, use subagents or a workflow instead |
| [Batch](https://code.claude.com/docs/en/commands.md) | `/batch` followed by the change | Needs git. Splits into 5 to 30 units, each in its own worktree and with its own PR, after the user approves the plan |
| [Background sessions](https://code.claude.com/docs/en/agent-view.md) | `claude agents` or `claude --bg "..."`; in the desktop app, parallel sessions with the Worktree option | For unrelated tasks. May commit, push and open a draft PR unless the prompt says otherwise |
| [Loop](https://code.claude.com/docs/en/scheduled-tasks.md) | `/loop 15m ...` | For polling, not for "work until done". Ends after 30 days |
| [Scheduled task](https://code.claude.com/docs/en/routines.md) | `/schedule ...` for the cloud; Code tab, Scheduled in the desktop app for local | Cloud tasks need a GitHub repo. Local ones run only while the app is open and the PC is awake |
| Deep research | `/deep-research` and the question | Web research with cross-checked sources |

Subagents or a team? Use subagents when each worker only has to return a result. Use a team when workers must challenge each other's findings or agree on something, for example competing theories about a bug, or a frontend, a backend and a test owner who share a contract.

With the agent teams flag on, Claude may start a subagent that it names as a teammate. If that is unwanted, set the flag to `0`.

## Combining options

- **Goal and subagents:** documented. The goal check waits until running subagents finish.
- **Goal and auto mode:** documented. A goal does not change the permission mode, so without auto mode it still stops at permission prompts.
- **Goal and workflows:** not documented. The safest order is `/effort ultracode` first, then `/goal`. A workflow can also hold its own finish line: "use a workflow to fix the type errors until the check passes or two rounds make no progress".
- **Goal and an agent team:** not documented. Tell the user it is untested.
- **`/loop`, `/batch` and `/effort ultracode` in the desktop app:** the docs do not say. If one is missing from the `/` menu, use the terminal.
- The `ultracode` keyword works only in a message the user types. It is ignored in `claude -p` and scheduled tasks. A passing mention can switch it on, so when a prompt should not start a workflow, leave the word out or put it in backticks.

## Settings the user controls

The prompt text cannot set the model, the session effort or the permissions, so they go under "Before you paste".

- **Effort:** the default is medium. Suggest `/effort high` when edge cases or verification matter, or for a long unattended run. It is saved as the new default for that model.
- **Model:** the default Opus fits most coding. Sonnet costs less for routine work. Fable suits the hardest and longest tasks, but may bill to usage credits; the `/model` menu shows it.
- **Permissions:** auto mode for unattended runs. Terminal sessions normally start in it: check that the status bar says "auto mode on", and press Shift+Tab only if it does not. In the desktop app, use the mode selector. Auto mode can push, even to the default branch, and a limit written only in the prompt can be lost when a long chat is compacted. If a limit must hold, suggest deny rules, for example `Bash(git push *)` and, on Windows, `PowerShell(git push *)`. They catch the usual form only, so a protected branch on the server is safer.
- **Isolation:** a worktree when another session works in the same repo. The prompt can ask for it: "work in a worktree". Files ignored by git, such as `.env`, are not copied unless `.worktreeinclude` lists them.
- **Hard caps:** `--max-turns` and `--max-budget-usd` work only with `claude -p`. Elsewhere, put the limit in the goal text.

Before an unattended run, check five things: it knows what done looks like, it can check its own work, it is clear what it may touch, something stops it, and the result goes somewhere a person approves it. The PC must stay awake.

## Sources

- [Best practices](https://code.claude.com/docs/en/best-practices.md), [run agents in parallel](https://code.claude.com/docs/en/agents.md), [auto mode](https://code.claude.com/docs/en/auto-mode-config.md), [models and effort](https://code.claude.com/docs/en/model-config.md), [changelog](https://code.claude.com/docs/en/changelog.md)
- [Anthropic prompting best practices](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices.md), and the guide for the newest model in the same section
