# Launching in Codex

Checked on 2026-12-22 against the Codex docs and CLI 0.179.0. This changes quickly. If something here does not match what the user sees, trust the linked page and tell the user.

## Options

| Option | How to start | Limits to know |
| :- | :- | :- |
| Normal chat | Paste the prompt | One chat for each outcome |
| Plan mode | `/plan` and the prompt | Good for "interview me first". When the plan is accepted, Codex can start a fresh chat with it |
| [Goal](https://learn.chatgpt.com/docs/long-running-work.md) | `/goal` and the prompt, in the desktop app, CLI or IDE | 4,000 characters in the CLI; put longer detail in a file and point to it. `/goal pause`, `/goal resume` and `/goal clear` control it in the CLI. It pauses when it needs a decision. The docs describe no turn limit, so stop on progress instead: "stop and report when two attempts in a row bring no progress" |
| [Persistent mode](https://learn.chatgpt.com/docs/long-running-work.md) | Desktop app with GPT-6.3 Astra: turn it on in Settings, General, then pick the infinity button in the model picker | For hours of iteration, or for waiting for input and reacting. Uses many more tokens. On supported models `/goal` turns it on |
| [Subagents](https://learn.chatgpt.com/docs/agent-configuration/subagents.md) | Ask in the prompt: "use subagents as needed", or say how to split the work and what each returns | Codex starts them when the prompt, `AGENTS.md` or a skill asks. Best for reading, testing and reviewing. For parallel edits, give each separate files |
| [Ultra](https://learn.chatgpt.com/docs/models.md) | Model picker, when the model supports it | Codex splits the work between subagents by itself. Only for ambitious work that splits cleanly |
| [Worktree](https://learn.chatgpt.com/docs/environments/git-worktrees.md) | Worktree option under the message box in the app, `/worktree` in the CLI | For parallel chats that edit the same repo |
| [Scheduled task](https://learn.chatgpt.com/docs/automations.md) | Scheduled, in the desktop app or on the web | The CLI cannot create them. Tasks that need local files run only while the PC and the app are on |
| Scripted run | `codex exec "..."` | One run without questions. The docs do not say whether `/goal` works in it |

Workflows, `ultracode`, agent teams and `/batch` belong to Claude Code. The Codex pages checked show no equal for them, so use the Codex column in the skill's table. In a Codex prompt write "subagents", also when the user says teammates or workflow, and tell them in one line. If the work clearly needs one of these, suggest Claude Code for that task.

## Settings the user controls

Text inside a prompt cannot switch these on, so they go under "Before you paste".

- **Model:** GPT-6.2 Sol for everyday work. GPT-6.3 Astra for the hardest work across several packages or services. GPT-6 Luna for small, repeated tasks, at High.
- **Reasoning:** start with the level the model selects. Medium is enough for a quick survey, High for tracing one cause across systems, Extra High for long work with many steps. In the CLI: `/model`.
- **Permissions:** a goal does not widen access. For an unattended run, set them first, so routine steps don't stop it: `/permissions` in the CLI, or the selector under the message box in the app and IDE. Say in the prompt whether it may push or open draft PRs. The PC must stay awake.

## Sources

- [Codex best practices](https://learn.chatgpt.com/guides/best-practices.md), [prompting in Codex](https://learn.chatgpt.com/guides/prompting-gpt-6-2-astra.md), [CLI commands](https://learn.chatgpt.com/docs/developer-commands.md?surface=cli), [models](https://learn.chatgpt.com/docs/models.md)
- [OpenAI guide for the latest model](https://developers.openai.com/api/docs/guides/latest-model/gpt-6.3-astra.md), section "Prompting best practices"
