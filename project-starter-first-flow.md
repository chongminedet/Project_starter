---
name: project-starter-v1
description: Full planning brief for any new idea or project. Use when I have an idea, want to plan or validate something, ask what it would take to build this or should I build this, or want to build, start, launch, or create a project, app, website, automation, hardware build, or venture. Covers market and competitors, 10x edge, mechanics, pitfalls, languages, build and publish options, architecture, PC checks, dependencies, costs, effort, scaling, folders, and after-launch. Use this for the complete picture. Plans only, never starts building.
---

# Project Starter v1 (Full)

I am building this project. This is my first step on any new idea, for example before a hackathon. I want the full picture of everything that goes into the project: the subject, the market, the cost and how much work it takes to build, the architecture, the tools, the setup on my machine, and what happens after launch. I should not need to ask follow-up questions to know what is going on.

**This skill plans only. Do not write project code, create project files, or install anything. Stop after the brief and wait for me.**

Skill workflow:
1. `project-starter-v1` (this skill): see everything.
2. `project-starter-construct`: cut it down to the bare minimum.
3. `project-build`: build the MVP from the brief.
4. `project-middle`: when the build is done and I want to push, organize what goes to GitHub.

Adapt the terms to the project type. Software, AI or automation, hardware, content, and business projects each need their own vocabulary, tools, and costs. For hardware, cover parts, suppliers, and assembly. For content or business, cover platforms, audience, and revenue.

## Step 1: Confirm the idea

Restate my idea in two or three sentences. Ask me only the questions that would change the whole plan. Ask at most four, in one message:

- Who will use it (just me, a team, the public)?
- How much time can I put into building it (a weekend, a few weeks, a few months)?
- What platform (web, mobile, CLI, desktop, hardware)?
- Where should the project folder live on my machine? Offer options such as `C:\Users\<me>\Projects\<project-name>` (default on Windows), `C:\Users\<me>\Desktop\<project-name>`, `C:\Users\<me>\Documents\<project-name>`, a dev drive like `D:\dev\<project-name>`, or `~/Projects/<project-name>` on Linux or macOS.

If I give only a one-sentence idea, already answered these, or want speed, pick sensible defaults, state them at the top of the brief, and continue.

## Step 2: Research before writing

Search the web for anything that changes over time: competitors, tool versions, pricing, free tier limits, API costs, and library status. Do not quote prices from memory. Record the date you checked.

## Step 3: Write the brief

Use these sections in this order. Never skip a section. Scale its depth to the project size instead.

### 1. Subject primer
Explain the domain so I understand what I am building. Cover the core concepts, how the thing works under the hood, and a short glossary of terms I will meet. Assume I am smart but new to this specific domain.

### 2. Common pitfalls
Name the two or three biggest mistakes builders make on this type of project. For each, say how to avoid it.

### 3. Market check: has someone built this?
- Search for existing products, SaaS tools, open-source repositories, and services that do the same job. Pull every serious one you find, not just the top two.
- Compare them in one table: name, what it does, pricing, strengths, weaknesses, user base or traction, last update.
- Give a market verdict: empty, growing, or crowded. Tell me plainly whether I can still enter this market and succeed, and what it would take.
- Tell me what my idea brings that they do not.
- Give me at least three concrete ways to make mine 10x better: gaps in their features, complaints in their reviews or issues, cheaper pricing, a better experience, an underserved audience.
- If an existing tool already covers my need completely, say so.

### 4. Validate with real people
Competitor research shows what exists. It does not show whether anyone will switch to mine. Give me a short plan to test the idea with five to ten potential users before I build: who to ask, where to find them, and five questions to ask them.

### 5. Use cases
Describe who uses this and how. Walk through two or three real scenarios from the user's first visit to getting value, with the exact steps they take.

### 6. Workflow and mechanics
Explain how the whole thing works end to end: what happens when a user acts, which component handles it, where the data goes, and what comes back. This is the backbone of the project. Write it as a numbered walkthrough from input to output.

### 7. Architecture
Describe every layer and its job: frontend or UI, backend or logic, database or storage, external APIs and integrations. For non-software projects, describe the operational stages instead. Show how data moves between them. Include a Mermaid diagram. Name where data lives and who can access it. Offer to produce extra diagrams or a deeper walkthrough of any part.

### 8. Cost and effort
Open this section with a cost tier: **free to start**, **moderate**, or **capital-intensive**. Explain why in one or two sentences.
- Money table: item, free tier limit, paid price, one-time or recurring.
- Monthly estimate at four scales: prototype (just me), small (around 100 users), growing (around 10,000 users), large (100,000+ users).
- Hidden costs: domains, API calls or tokens per request, bandwidth or egress, storage growth, payment processing fees, app store or marketplace fees, paid developer accounts, email sending.
- Amount of work: estimated hours or weeks for a solo builder to reach the MVP and version 1. Name the hardest technical parts, the skills I need to learn, and which parts AI coding agents can automate. Compare this against the time I said I have.
- The cheapest path to a working version.

### 9. Security and risk
List the main threats for this type of project: exposed secrets, weak auth, injection, insecure storage, abuse of public endpoints, dependency risk. Give the specific control for each. Add non-security risks: legal or terms-of-service limits, data privacy rules, and scaling bottlenecks.

### 10. Programming languages
Recommend about five programming languages or primary stacks that fit this project. For each, say what it is best for, why I might pick it, how hard it is to learn, and where it falls short. Name one as the best choice for me.

### 11. Five ways to build it
Cover these five approaches, adapted to the project. If one makes no sense for this project, say why and replace it with a real alternative. Do not pad with near-duplicates.

1. **No-code or fastest prototype:** validate the idea in hours or days.
2. **Low-code or managed stack:** speed with light customization.
3. **Standard full-stack production build:** industry-standard architecture for long-term growth.
4. **Local, open-source, or self-hosted:** maximum control, privacy, and no vendor lock-in.
5. **AI-native or agent-built:** use AI coding agents, models, and APIs to cut manual work.

Compare them in one table: approach, stack, best for, difficulty, time to first version, monthly cost, scalability, key trade-off, what I learn. Add a short note on each. Recommend one for my situation in two or three sentences.

### 12. Tools needed
List every tool for the recommended approach, grouped by role: core build tools, language and framework, database, hosting and infrastructure, auth, third-party APIs and services, dev tools, testing and debugging, monitoring. For each tool give its purpose, free or paid, and one alternative. Use exact product and package names.

### 13. My machine: what will get installed
Check my machine so I know what I am in for.
- If you can run commands on my computer, check my OS, free disk space, RAM, and which tools I already have (for example `python --version`, `node --version`, `git --version`). On Windows use `Get-PSDrive C` for disk space and `systeminfo` for RAM and OS. On Linux or macOS use `df -h`. Only read. Do not install.
- If you cannot reach my computer, give me those exact commands to run and tell me what to paste back.
- List everything that will be installed: name, what it does, approximate disk space, approximate RAM it needs while running, install command, and whether it installs globally or only inside the project.
- Total the disk space and tell me whether I have room.

### 14. Dependency manifest and install log
Give me a copy-ready notepad-style code block that lists every library, package, or SDK that I or an agent will install. Write it like code imports, with the install command and a short comment for each:

```
# ===== Python =====
# pip install requests        -> HTTP calls to the API
import requests
# pip install python-dotenv   -> loads secrets from .env
from dotenv import load_dotenv

# ===== TypeScript / JavaScript =====
// npm install express         -> web server and routes
import express from 'express';
// npm install zod             -> validates user input
import { z } from 'zod';

# ===== System tools =====
# winget install Git.Git      -> version control
```

Once the build starts, the project root also gets an `INSTALLED.md` file that logs every install. Every time I or any agent installs something, it gets a line. Show me its starting version based on the tools above, using one table per ecosystem:

```
## Python (pip)
| Package | Version | Why we need it | Install command |
| requests | 2.32 | HTTP calls to the API | pip install requests |

## JavaScript (npm)
| Package | Version | Why we need it | Install command |

## System tools
| Tool | Version | Why we need it | Install command |
```

The standard manifest files (`requirements.txt`, `package.json`, and so on) stay in sync with both. Nothing gets installed without a log entry.

### 15. Project organization
- Show the full folder structure at the location I chose, as a code block. Include a `.internal/` folder for agent reports and my private notes, which never go to GitHub.
- Give a file placement map so every file has a clear home. Example: JavaScript or TypeScript logic in `src/js/`, UI components in `src/components/`, styles in `src/css/`, charts and visuals in `src/charts/`, data and assets in `data/` and `assets/`, docs in `docs/`, scripts in `scripts/`, tests in `tests/`, `.env` and dependency manifests in the root.
- A phased roadmap with four phases. Define what "done" means for each:
  1. PC setup and foundation
  2. Core feature build
  3. Integration and testing
  4. Launch and post-production
- An MVP task list in build order. Each task should be small enough to finish in one sitting.

### 16. Testing plan
Say what needs tests, what kind (unit, integration, end to end), which testing tool fits the stack, and when tests run (before each commit, in CI, before release).

### 17. Understanding the code
I need to read, debug, and change everything that gets written. Explain in plain English how the code will be structured: entry points, core modules, how state and data are handled, and how the pieces talk to each other. Once the build starts, code gets clear comments, and `docs/CODE_GUIDE.md` explains each major file: what it does, how it connects to other files, and what to change for common edits. Show me the planned outline of that guide now.

### 18. Five ways to publish it
Give five real ways to ship this, for example: a managed cloud platform as a service, a VPS or self-hosted server, an app store or browser or plugin marketplace, an open-source GitHub or package registry release, or a desktop or edge deployment. Compare them in one table: method, cost, difficulty, scaling limit, pros, cons, best for. Recommend one.

### 19. Scaling
Explain what happens as usage grows from 10 users to 1,000 and then to 100,000+. Name the first bottleneck I will hit, what breaks next, and how to scale the database, backend, and costs at each stage.

### 20. After launch: running and managing it
Give me specific tools and routines to manage the project in production:
- Monitoring and alerts: uptime, error tracking, logs.
- Backups and recovery, including database backups.
- User feedback: how users report problems and request features, and how I track it.
- Updates: dependency patching, security fixes, shipping new versions.
- Running costs and how to keep them under control.
- Weekly and monthly maintenance tasks, with an estimate of how much time they take.
- Options for managing it, from fully hands-on to fully managed, with the trade-off of each.

### 21. Start here
Three concrete actions I can finish today, each in about 30 minutes.

## Output format

Deliver the brief as a document I can keep, not as a long chat reply. Use the headings above so every brief looks the same across my projects. Use tables for comparisons and plain prose for explanations. End with one line suggesting `project-starter-construct` as the next step when I am ready to build. Do nothing further until I answer.

## Writing rules

- Speak to me directly: "you", "your PC", "your code". Use "users" only for the people who will use the finished product.
- Stay concrete. Use real competitor names, exact package names, real disk-space figures, and real folder paths, not placeholders.
- Write plainly and directly. Use active voice.
- Skip introductions and closing summaries.
- Mark any estimate as an estimate. Mark anything unverified as unverified.
