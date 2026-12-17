# Project Starter Skills

Four skills that carry a project from a raw idea to a clean GitHub repo. Each skill does one job, stops when it is done, and names the next skill for you to run.

These files follow the [Agent Skills](https://agentskills.io) open standard: Markdown with a small frontmatter header (`name` and `description`). The format was originally developed by Anthropic and is now used across many AI tools. Nothing inside the files needs editing, and any AI that can read a file can follow them.

## The pipeline

| Step | Skill | File in this repo | What it does |
| --- | --- | --- | --- |
| 1 | `project-starter-v1` | `project-starter-first-flow.md` | Full planning brief: market, pitfalls, architecture, costs, five ways to build, five ways to publish, scaling, after-launch. Plans only. |
| 2 | `project-starter-construct` | `project-construct-second_flow.md` | Lean planning brief: MVP scope in and out, stack, install list, folder tree, task list in build order. Plans only. |
| 3 | `project-build` | `project-build.md` | Executes the task list end to end, logs every install to `INSTALLED.md`, keeps `docs/CODE_GUIDE.md` current, commits locally at checkpoints, then reviews everything built including what is still running. Never pushes. |
| 4 | `project-middle` | `project-commit.md` | Sorts every file into push, keep private, or ignore. Moves agent notes to `.internal/`, hardens `.gitignore`, scans for secrets, checks unpushed commits, and waits for your approval before pushing. |

Start with step 1 for the full picture, or step 2 if you want the shortest path to a build. Steps 1 and 2 never write code. Step 3 never pushes. Step 4 never commits without your OK.

## Install

Pick your tool. The skill names in the pipeline table are the names the files use to find each other, so name them the same way when you install.

### Any chatbot (ChatGPT, Gemini, Claude, and the rest)

No install. Start a new chat, paste the contents of `project-starter-first-flow.md`, and say "follow this skill." When the skill names the next step, paste that file too.

### Claude Code

Claude Code reads the standard folder form: one folder per skill with a `SKILL.md` inside.

| Create this folder | Save this repo file inside it as |
| --- | --- |
| `~/.claude/skills/project-starter-v1/` | `SKILL.md` (from `project-starter-first-flow.md`) |
| `~/.claude/skills/project-starter-construct/` | `SKILL.md` (from `project-construct-second_flow.md`) |
| `~/.claude/skills/project-build/` | `SKILL.md` (from `project-build.md`) |
| `~/.claude/skills/project-middle/` | `SKILL.md` (from `project-commit.md`) |

Use `.claude/skills/` inside a repository instead of `~/.claude/skills/` to limit the skills to one project. Load a skill with `/project-starter-v1`, or just describe your idea and Claude loads it when the description matches.

### OpenCode

Copy the four files into your OpenCode global skills folder, renaming each one to its skill name:

| From this repo | Save as |
| --- | --- |
| `project-starter-first-flow.md` | `project-starter-v1.md` |
| `project-construct-second_flow.md` | `project-starter-construct.md` |
| `project-build.md` | `project-build.md` |
| `project-commit.md` | `project-middle.md` |

Target folder:

- Windows: `%USERPROFILE%\.config\opencode\skills\`
- Linux and macOS: `~/.config/opencode/skills/`

A skill's ID comes from its file name in OpenCode, which is why the rename matters.

Alternative: clone this repo anywhere and add it as a skill source:

```jsonc
// opencode.jsonc
{
  "$schema": "https://opencode.ai/config.json",
  "skills": ["~/Projects/Project_starter"]
}
```

With this method the IDs are the repo file names (`project-starter-first-flow`, `project-construct-second_flow`, `project-build`, `project-commit`), so two of the cross-references between skills will not match exactly. OpenCode still surfaces them by description, but the renamed copy install above is the clean path.

### Other agents

Any tool that reads the Agent Skills format works the same way as Claude Code: find your tool's skills folder, give each skill its own folder with a `SKILL.md` inside, and use the skill names from the pipeline table as the folder names. Check your tool's documentation for the exact path.

Tools that only read project instruction files, such as `AGENTS.md` or editor rules, do not auto-discover skills, but they still work with the paste method above.

## Use

Open a chat with your AI tool and describe your idea, or load a skill directly by name. The skill asks its questions, researches the current market and prices, and hands you a brief to keep. When the brief is ready it points you to the next skill in the pipeline.

## House rules shared by all four skills

- Plain active voice, no em dashes or semicolons.
- Estimates are marked as estimates, unverified facts are marked as unverified.
- Nothing that costs money, installs globally, or is hard to undo happens without your approval.
- Research is done against the live web, never quoted from memory.
