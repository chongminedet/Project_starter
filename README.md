# Project Starter Skills

Four OpenCode skills that carry a project from a raw idea to a clean GitHub repo. Each skill does one job, stops when it is done, and names the next skill for you to run.

## The pipeline

| Step | Skill | File in this repo | What it does |
| --- | --- | --- | --- |
| 1 | `project-starter-v1` | `project-starter-first-flow.md` | Full planning brief: market, pitfalls, architecture, costs, five ways to build, five ways to publish, scaling, after-launch. Plans only. |
| 2 | `project-starter-construct` | `project-construct-second_flow.md` | Lean planning brief: MVP scope in and out, stack, install list, folder tree, task list in build order. Plans only. |
| 3 | `project-build` | `project-build.md` | Executes the task list end to end, logs every install to `INSTALLED.md`, keeps `docs/CODE_GUIDE.md` current, commits locally at checkpoints, then reviews everything built including what is still running. Never pushes. |
| 4 | `project-middle` | `project-commit.md` | Sorts every file into push, keep private, or ignore. Moves agent notes to `.internal/`, hardens `.gitignore`, scans for secrets, checks unpushed commits, and waits for your approval before pushing. |

Start with step 1 for the full picture, or step 2 if you want the shortest path to a build. Steps 1 and 2 never write code. Step 3 never pushes. Step 4 never commits without your OK.

## Install

Copy the four files into your OpenCode global skills folder, renaming each one to its skill name. The skills refer to each other by these names, so the rename matters.

| From this repo | Save as |
| --- | --- |
| `project-starter-first-flow.md` | `project-starter-v1.md` |
| `project-construct-second_flow.md` | `project-starter-construct.md` |
| `project-build.md` | `project-build.md` |
| `project-commit.md` | `project-middle.md` |

Target folder:

- Windows: `%USERPROFILE%\.config\opencode\skills\`
- Linux and macOS: `~/.config/opencode/skills/`

A skill's ID comes from its file name. The frontmatter `name` is only the display label.

### Alternative: point OpenCode at a clone

Clone this repo anywhere, then add it as a skill source:

```jsonc
// opencode.jsonc
{
  "$schema": "https://opencode.ai/config.json",
  "skills": ["~/Projects/Project_starter"]
}
```

With this method the IDs are the repo file names (`project-starter-first-flow`, `project-construct-second_flow`, `project-build`, `project-commit`), so two of the cross-references between skills will not match exactly. OpenCode still surfaces them by description, but the renamed copy install above is the clean path.

## Use

Open a chat in OpenCode and describe your idea, or load a skill directly by mentioning it, for example `@project-starter-v1`. The skill asks its questions, researches the current market and prices, and hands you a brief to keep. When the brief is ready it points you to the next skill in the pipeline.

## House rules shared by all four skills

- Plain active voice, no em dashes or semicolons.
- Estimates are marked as estimates, unverified facts are marked as unverified.
- Nothing that costs money, installs globally, or is hard to undo happens without your approval.
- Research is done against the live web, never quoted from memory.
