---
name: project-middle
description: Use whenever a project or part of one is ready for git: commit, push, upload, publish, or share my project to GitHub or any remote, prepare the repo for other people, clean up before pushing, or the build is done. Sorts every file into push or keep private, hides agent reports and secrets, and checks before pushing.
---

# Project Middle (Ready to Push)

I have built something and I want to push it to GitHub. Organize the project so only the files that belong in the public repo go up. Nothing private, nothing an agent wrote for another agent, and no secrets.

**Do not commit or push anything until I approve the final file list.**

Skill workflow: `project-starter-v1` (see everything), `project-starter-construct` (bare minimum), `project-build` (build the MVP and commit locally), then this skill (clean up and push).

## Step 1: Scan the project

List every file and folder in the project (respect any existing `.gitignore`, but also check what it misses). Run `git status` if Git already exists. If Git does not exist yet, tell me and offer to run `git init`.

## Step 2: Sort every file

Put each file into one of three groups and show me the result as a table: file, group, reason.

**Push to GitHub:** what another developer needs to understand, run, and contribute.
- Source code, tests, and config templates
- `README.md`, `docs/CODE_GUIDE.md`, `INSTALLED.md`, `LICENSE`
- Manifest and lock files (`package.json`, `package-lock.json`, `requirements.txt`, and so on)
- `.env.example` with placeholder values only

**Keep private (move to `.internal/`):**
- Anything agents wrote for each other: handoff notes, task reports, status logs, plans passed between agents
- Security scan reports and audit output
- Reports and notes written for me to read, including the project brief
- Chat exports and AI conversation logs

**Ignore (never tracked):**
- Secrets: `.env`, API keys, tokens, credentials, private keys
- Dependencies, build output, caches, and editor files (`node_modules/`, `dist/`, `build/`, `__pycache__/`, `.venv/`, `.vscode/`, `.idea/`, `.DS_Store`)

If a file could go either way, ask me.

## Step 3: Organize

Move every "keep private" file into `.internal/`, using these subfolders:

```
.internal/
  agents/      handoffs and reports between agents
  security/    scan results and audit notes
  notes/       reports and notes for me
  brief/       project-starter briefs
```

Fix any references that break because a file moved.

## Step 4: Update .gitignore

Create or update `.gitignore`. Start from the standard template for the stack, then make sure it includes:

```
# Private: agent reports, security output, personal notes
.internal/

# Secrets
.env
.env.*
!.env.example
*.pem
*.key
```

Show me what you added.

## Step 5: Check before pushing

1. Scan every file headed to GitHub for secrets: keys, tokens, passwords, connection strings. Recommend `gitleaks` and show how to run it, plus how to set it as a pre-commit hook for next time.
2. Run the project's tests if they exist. Report failures before going further.
3. Confirm `.env.example` exists and lists every key the code reads, with placeholder values.
4. Check that `README.md` explains what the project is and how to run it. If it is missing or thin, offer to draft it.

## Step 6: Check local commits that are not pushed yet

`project-build` commits locally at every checkpoint, so private files or secrets can sit in commit history even when they are not staged now.

1. Run `git log origin/<branch>..HEAD --stat` (or `git log --stat` if nothing was ever pushed) and list every file in those commits.
2. Scan those commits for secrets with `gitleaks git` or an equivalent history scan.
3. If a private file or secret appears in an unpushed commit, tell me which commit and which file. Offer to clean it out of the local history before pushing, and explain the command first. This is safe only because those commits have not left my machine yet.

## Step 7: Fix anything already pushed

If a private file or secret is already tracked, remove it from tracking with `git rm --cached <file>` and confirm `.gitignore` covers it. If a secret ever reached GitHub, tell me to rotate it now. Removing it from history does not make it safe again.

## Step 8: Final list and my approval

Show me the exact list of files that will be committed. Wait for my OK. Commit messages are mine to write, so ask me for one or let me commit myself. Push only after I say go.

## Writing rules

- Write plainly and directly. Use active voice.
- Skip introductions and closing summaries.
