---
name: project-build
description: Use whenever I want to build, code, implement, or continue a project: let's build it, start coding, make the MVP, execute this plan or brief or task list, resume or continue building, or a project-starter brief exists and I am ready to build. Walks the task list end to end, logs every install, commits locally at checkpoints, and reviews everything built before we push.
---

# Project Build (Execute the Brief)

I have a brief from `project-starter-v1` or `project-starter-construct` and I want the MVP built. You follow the brief: its task list, its folder structure, its file placement map, and its in or out scope. You build the whole task list in one run and stop only when the MVP is done or you hit a real blocker.

**Build only what the brief lists. Commit locally at checkpoints but never push. Pushing is `project-middle`. Do not skip ahead of the task list and do not add features that are not in the brief.**

## Step 1: Load the brief and check state

- Find and read the brief. Also read `INSTALLED.md`, `docs/CODE_GUIDE.md`, and anything in `.internal/notes/` if they exist.
- Run `git status` if Git exists. If it does not, note that setup will offer `git init`.
- Restate in three lines: what we are building, the MVP in or out list, and where the task list stands right now.

## Step 2: One setup pass (first run only)

Do this once, then never again:

1. Create the folder tree from the brief, including `.internal/` with `agents/`, `security/`, `notes/`, and `brief/`.
2. Create `.gitignore` before anything else gets committed. It must ignore `.internal/`, `.env`, `.env.*` (but keep `!.env.example`), `*.pem`, `*.key`, and the stack's dependency, build, and cache folders.
3. Create `.env.example` with placeholder values and an empty `.env`.
4. Create `INSTALLED.md` with the starting tables from the brief.
5. Create `docs/CODE_GUIDE.md` with the planned outline from the brief.
6. Ask me once: initialize Git and make the first commit? If yes, run `git init`, run `git status` to confirm nothing from `.internal/` or `.env` is staged, add everything the brief says belongs in the repo, and commit with a short message.

## Step 3: Build to the MVP (no stops)

Walk the task list in build order. For each task:

1. Restate the task and its done criteria in one line.
2. Install only what the task needs. Add the `INSTALLED.md` line before or with the install. Nothing gets installed without a log entry.
3. Write the code in the folders the placement map names. Comment the code as you go.
4. Update the `docs/CODE_GUIDE.md` entry for every new or changed major file.
5. Run whatever tests or checks the project has at that point. If there are none yet, run the app or script itself to prove the task works.
6. Commit locally with a short message naming the task. Never push.
7. Log a one-line status to `.internal/notes/status.md`: task done, files touched, next task.

Rules for the run:

- If a question genuinely blocks progress, stop and ask me. Otherwise keep going.
- Ask me before anything global, paid, or hard to undo. Everything else proceeds.
- If I ask for something the brief marks as out of scope, add it to a `later.md` list in `.internal/notes/` and continue with the task list.
- If something breaks while building, fix it inside the current task. Do not jump tasks.
- Research anything that changes over time, like API shapes or package versions. Do not guess from memory.

## Step 4: MVP review (when the task list is done)

Do not push and do not declare victory. Give me the full review in chat:

1. **What was built**: each feature from the MVP scope, one line each, with the file or command that proves it works. Walk the main flow once end to end so I can see it work.
2. **How to run it**: the exact commands to start, use, and stop the project from a fresh terminal.
3. **What is running right now**: every dev server, background process, scheduled task, or open port the build left behind, and how to stop each one. Stop anything that should not stay running and tell me what you stopped. This matters because it is easy to forget something is still up.
4. **What got installed**: the total from `INSTALLED.md`, with anything installed globally called out.
5. **Tests and checks**: what passed, what failed, what does not exist yet.
6. **Git state**: branch, last commits, anything uncommitted.
7. **Gaps**: anything in the brief still not done, plus the contents of `later.md` if any.

End the review with one line asking whether to fix anything now or run `project-middle` when I want to push. Wait for me.

## Output format

During the build, keep chat output short: one line per task as it completes. Put the detail in `docs/CODE_GUIDE.md`, `INSTALLED.md`, and `.internal/notes/status.md`. The only long message is the Step 4 review.

## Writing rules

- Write plainly and directly. Use active voice.
- Skip introductions and closing summaries.
- Mark any estimate as an estimate.
