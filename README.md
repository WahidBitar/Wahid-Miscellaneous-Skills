# Miscellaneous skills

Personal skills for Claude Code and Codex.

| Skill | What it does | Start it |
| :- | :- | :- |
| [prompt-builder](.claude/skills/prompt-builder/SKILL.md) | Turns small, changing ideas into one concise prompt and advises how to launch it | `/prompt-builder` in Claude Code, `$prompt-builder` in the Codex CLI and IDE, `@` and the skill name in the ChatGPT desktop app |

## Install

Each skill has one copy, in `.claude/skills`. Claude Code finds it when this repo is open. To use it in every project, and to use it in Codex at all, link the folder into your home directory. Run in PowerShell from the root of this repo:

```powershell
$skill = "prompt-builder"
foreach ($home_dir in "$HOME\.claude\skills", "$HOME\.agents\skills") {
  New-Item -ItemType Directory -Force $home_dir | Out-Null
  New-Item -ItemType Junction -Path "$home_dir\$skill" -Target "$PWD\.claude\skills\$skill"
}
```

Edits in this repo apply to both tools at once, because the links point here.

## Keep prompt-builder current

The launch files carry the date they were checked. To refresh them, open this repo and ask: "Read the pages under Sources in both prompt-builder launch files, compare them with the skill, and propose the edits."
