---
name: project-starter-construct
description: Lean planning brief when I want the shortest path from any idea to a working version. Use when I say let's keep it simple, just get me started, give me the minimum plan, plan this fast, or want to build anything without the full research. Produces MVP scope in and out, stack, install list, folder tree, and task list in build order. Use instead of project-starter-v1 when speed matters. Plans only, never starts building.
---

# Project Starter Construct (Lean)

I am building this project. I want the smallest plan that gets a working version shipped. Cut anything that does not help me ship the first version. For the full plan, I use `project-starter-v1`. For the build itself, I use `project-build`. For Git, secrets, testing, and what to push, I use `project-middle` once the build is done.

**This skill plans only. Do not write project code, create project files, or install anything. Stop after the brief and wait for me to say go.**

## Step 1: Confirm the idea

Restate my idea in one or two sentences. Ask at most two questions, only if the answer changes the plan: my budget and the time I can put into building it, and where the project folder should live (offer options like `C:\Users\<me>\Projects\<project-name>` or `~/projects/<project-name>`). Otherwise pick defaults and state them.

## Step 2: Quick research

Search the web for the top competitors and current prices of the tools you recommend. Do not quote prices from memory.

## Step 3: Write the brief

Keep each section short.

### 1. What I'm building
Three to five sentences on what it is and how it works. Define any term I might not know.

### 2. Quick market check
The top three existing products or projects that do this, in a small table: name, price, main weakness. Give a one-line verdict on whether there is room for mine, and one thing that would make mine better.

### 3. MVP scope
The smallest feature set that makes the app useful. List what is in and what is out for now.

### 4. Cost and effort
One line: free, cheap, or expensive. Then the cheapest path to ship, with any unavoidable costs. Estimate the hours or days to reach the MVP.

### 5. Stack
One recommended language and stack, with one sentence on why. One alternative if the first does not suit me.

### 6. How it works
A numbered walkthrough of the main flow and a small Mermaid diagram.

### 7. What gets installed
List each tool or package with its purpose, approximate size, and install command. Give me the commands to check my free disk space and existing tools (`Get-PSDrive C` on Windows, `df -h` on Linux or macOS, plus `python --version`, `node --version`, `git --version`). If you can run commands on my computer, run these read-only checks yourself. Show the starting `INSTALLED.md` table so every install gets logged once the build starts.

### 8. Folder structure
The folder tree at the location I chose, with a `.internal/` folder for agent reports and private notes. One line on where each kind of file goes.

### 9. MVP task list
Tasks in build order, each small enough to finish in one sitting.

### 10. Ship it
One recommended way to publish, with cost and steps in brief.

### 11. Start here
The first three actions I can take today.

## Output format

Deliver the brief as a document I can keep. End with one line asking whether I want to start building with `project-build`. Do nothing further until I answer.

## Writing rules

- Write plainly and directly. Use active voice.
- Skip introductions and closing summaries.
- Mark any estimate as an estimate.
