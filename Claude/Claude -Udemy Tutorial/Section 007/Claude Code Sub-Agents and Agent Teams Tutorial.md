---
title: "Claude Code: Sub-Agents & Agent Teams"
aliases:
  - Claude Code Sub-Agents Tutorial
  - Agent Teams Guide
tags:
  - claude-code
  - sub-agents
  - agent-teams
  - tutorial
  - ai-tooling
type: tutorial
source: Course transcript (Lectures 52-56)
status: draft
created: 2026-12-02
---

# Claude Code: Sub-Agents & Agent Teams

> [!abstract] What you'll learn
> - What **sub-agents** are and the context-window problem they solve
> - How to create sub-agents with the `/agents` command (scope, tools, model, color, memory)
> - How a sub-agent file is structured (front matter + system prompt)
> - Running sub-agents in the **background**, in **parallel**, or **chained**
> - The built-in sub-agents, scope priority, and all front matter fields
> - **Agent teams**: how they differ from sub-agents and when to use them

## Table of Contents

- [[#1. The Problem: Context Overload]]
- [[#2. What Are Sub-Agents?]]
- [[#3. Demo 1: Bug-Investigator Sub-Agent]]
- [[#4. Anatomy of a Sub-Agent File]]
- [[#5. Invoking Sub-Agents & Background Execution]]
- [[#6. Demo 2: Three Reviewers in Parallel]]
- [[#7. Official Docs Deep Dive]]
- [[#8. Common Patterns]]
- [[#9. Agent Teams]]
- [[#10. Sub-Agents vs. Agent Teams]]
- [[#Cheat Sheet]]

---

## 1. The Problem: Context Overload

Imagine you're on a large codebase and ask Claude Code:

```text
Run the full test suite, explore the authentication module,
fetch the latest API docs, and then fix the failing test.
```

Within minutes the main session's context window is flooded with:

- Hundreds of lines of test logs
- Walls of documentation
- File contents you'll never look at again

Everything piles up in the main conversation, pushing out what actually matters. The **compact** operation may run multiple times behind the scenes, so by the time Claude starts fixing the failing test it may have **lost useful information**.

> [!important]
> This is exactly the problem sub-agents were built to solve.

---

## 2. What Are Sub-Agents?

> [!tip] The architect analogy
> An architect building a house doesn't lay every brick or run every wire. They delegate to **specialists** (electrician, plumber, structural engineer), each of whom reports back with just the summary the architect needs. Claude Code does the same with sub-agents.

**Definition:** Sub-agents are **specialized AI assistants** that Claude Code can delegate tasks to. Each one has:

- A specific **purpose and area of expertise**
- Its **own separate context window** (so it doesn't pollute the main session)
- A configurable set of **allowed tools**
- A custom **system prompt** guiding its behavior

Claude Code ships with built-in sub-agents (general-purpose, Plan, Explore; see [[#7. Official Docs Deep Dive]]).

### Why use them?

| Benefit | Explanation |
|---|---|
| **Context management** | Large outputs stay inside the sub-agent; only a **summary** returns to the main session |
| **Specialized behavior** | e.g., one agent for performance only, another for security only |
| **Cost control** | Use a faster/cheaper model (Haiku) for simple subtasks instead of the costly main-session model |
| **Permission control** | Restrict which tools, skills or actions each sub-agent may use |
| **Reusability** | Create once, reuse across multiple projects |
| **Parallelism** | Multiple sub-agents work at the same time and report back summaries |

### Where sub-agents sit in the context picture

| Component | At session start | Later |
|---|---|---|
| `CLAUDE.md` | Fully loaded | - |
| Skills | Metadata only | Content loaded when used |
| MCP servers | Tool names only | Schema loaded on demand |
| Hooks | Run externally; zero cost unless they return extra context | - |
| **Sub-agents** | **Separate, isolated context** | Loaded in its own context when a task is delegated |

```mermaid
flowchart TD
    U[You] --> M[Main Claude Code session]
    M -->|delegates| A1[Sub-agent A<br/>own context]
    M -->|delegates| A2[Sub-agent B<br/>own context]
    M -->|delegates| A3[Sub-agent C<br/>own context]
    A1 -->|summary| M
    A2 -->|summary| M
    A3 -->|summary| M
    M --> R[Final synthesized answer]
```

---

## 3. Demo 1: Bug-Investigator Sub-Agent

> [!note]
> The demo code lives on the `agents` branch of the course GitHub repo.

### Step-by-step: create a sub-agent

Run the slash command:

```text
/agents
```

It first shows any running sub-agents. Then:

1. Go to the **Library** → **Create new agent**.
2. **Scope/location:** choose **Project** (or **Personal/User**). The UI only offers these two; other scopes are configured manually (see [[#Scope priority]]).
3. **Method:** choose **Generate with Claude** (recommended) rather than manual configuration.
4. **Describe the agent:** be comprehensive. Example used in the demo:

   > Use this agent when investigating and resolving complex bugs, runtime errors, or unexpected behaviors in the codebase. Trigger for broken features, console errors, React rendering issues, context or state-related bugs, routing problems with React Router, local storage inconsistencies, mock data or service layer issues, or any situation where the root cause is non-obvious and requires systematic debugging.

5. **Select tools:**
   - Deselect everything, then choose **Read-only**, **Edit** and **Execution** tools (bash/git).
   - No MCP tools needed for this agent.
6. **Select model:** Sonnet (default) / Opus / Haiku / **Inherit from parent**.
   - Sonnet and Opus are costlier than Haiku. Use a costlier model for complex tasks; use Haiku for low-intelligence subtasks.
   - *Inherit from parent* uses whatever model the main session uses.
7. **Pick a color** (red in the demo). Colors help you tell which sub-agent is doing what when several run in parallel.
8. **Configure memory:**

   | Memory scope | Where it's stored | Notes |
   |---|---|---|
   | **Project** | Project's agent-memory folder | Shared with the project |
   | **User** | Folder in your home directory | Usable across all projects |
   | **Local** | `agent-memory-local` under project root | For when you don't want to share the memory with others |
   | **None** | - | Memory disabled |

9. Review and press Enter to save.

**Result:** a new `agents` folder appears under `.claude/` containing `bug-investigator.md`, plus a dedicated **agent-memory** folder (empty at first; the agent fills it as it learns).

> [!success]
> You can start using the new sub-agent **without restarting** the session. `/agents` → Library now lists it with options: **Run agent**, **View agent**, **Edit agent**, **Delete agent**.

### The bug we planted

In `AuthContext`, near line 195, the login logic compares the entered email/password with stored demo users and sets a `foundUser` boolean. The demo changes the strict-equality check (`===`) to a **not** comparison (`!==`), so:

- Correct credentials → **"Invalid email or password"**
- Wrong credentials → login **succeeds**

Start the app (`npm run dev`, `localhost:5173`), click **Login → Show demo credentials → Sign in** and confirm the error.

### Run it

```text
I keep getting "invalid email or password" on the login page. Debug this issue
in the background and submit a report to me on your findings and fix recommendation.
```

- Claude launches the **bug-investigator** in the background.
- Meanwhile you can keep working, e.g., ask *"Explain this project."* in the main session.
- The footer shows a **local agent** running; `/agents` lists it under **Running**.
- When done, a summary appears: it found the `!==` and recommended `===`.
- Answer **yes** to apply the fix → approve the edit → sign in again → ✅ login works.

---

## 4. Anatomy of a Sub-Agent File

A sub-agent is simply a **Markdown file** with **YAML front matter** and a **body** (the system prompt).

```markdown
---
name: bug-investigator
description: Use this agent when investigating and resolving complex bugs... <examples>
tools: Read, Grep, Glob, Edit, Write, Bash
model: sonnet
color: red
memory: project
---

You are an elite debugging specialist with deep expertise in React 19, Vite 7,
React Router 7, Tailwind CSS 4 and front-end state management...
```

> [!note] Fields are optional
> Only `name` and `description` are mandatory. Everything else is optional.

### What Claude generated in the body

| Section | Purpose |
|---|---|
| **Persona / system prompt** | Sets the specialist personality. Becomes the sub-agent's **system prompt** whenever it's invoked |
| **Project context** | Tech stack and project details fed to the sub-agent session |
| **Debugging methodology** | Phase 1: triage symptoms → Phase 2: systematic investigation → Phase 3: root-cause identification → fix implementation → verification & prevention |
| **Output format** | Bug summary, Root cause, Fix, Verification, Watch out for, Escalation strategy |
| **Agent memory instructions** | Update memory with recurring bug patterns, fragile code areas, known local-storage key shapes, common pitfalls |
| **Memory types** | user, feedback, project, reference memory; what **not** to save; how to save; when to access memories |

> [!tip]
> Review the generated file and tune it to your needs. The default was "more than good enough" in the demo.

---

## 5. Invoking Sub-Agents & Background Execution

### Three ways to invoke

| Method | Example | Notes |
|---|---|---|
| **Automatic delegation** | Just describe your task | Claude matches the task to the sub-agent `description`. A good description matters |
| **Natural language** | `Use the test-runner sub-agent to fix failing tests` | No special syntax; name the sub-agent |
| **@-mention (forced)** | `@bug-investigator <your prompt>` | Type `@`, pick the agent name, press **Tab**. Guarantees that sub-agent is used |

### Foreground vs. background

| | Foreground | Background |
|---|---|---|
| Main conversation | **Blocked** until the sub-agent finishes | You **keep working** |
| Permission prompts / clarifying questions | Passed through to you | Permissions are requested **up front**, then anything not pre-approved is auto-denied; clarifying questions fail but the sub-agent continues |

**How to run in background:**

- Say so in your prompt: *"...in the background..."*
- Press **Ctrl+B** to push a running sub-agent to the background
- Claude may also decide on its own based on the task

**To disable all background task functionality**, set the documented environment variable in `settings.json` to `1`; Claude Code will then always run sub-agents in the foreground (see the official docs for the exact variable name).

> [!tip]
> You can also **stop** running agents with shortcuts, and inspect one by selecting it under **Running** in `/agents`.

---

## 6. Demo 2: Three Reviewers in Parallel

Create three more project-scope sub-agents (via `/agents` → Create new agent → Generate with Claude). All use **read-only tools**, **Sonnet**, and **project** memory.

| Agent | Color | Focus | Description (summary) |
|---|---|---|---|
| **coding-standards** | 🔵 Blue | Code quality | Evaluate recently written/modified code against coding standards, best practices, naming, structure, design patterns, exception handling, logging, documentation |
| **performance** | 🟢 Green | Performance **only** | Review new/refactored functions, data fetching, loops, API/DB/large-dataset code, *not* style, correctness or architecture |
| **security** | (your choice) | Security | Auth, authorization, data handling, user input, dependency additions; use proactively after code touching credentials, tokens, API keys, sessions, RBAC, forms, DB queries, external integrations |

> [!info] Why read-only?
> These agents only read code and give feedback, so they don't need edit, execution or MCP tools. Principle of least privilege.

With the bug-investigator, the project now has **four** sub-agents.

### The prompt

```text
Do a complete review of the code in src/components. The review should cover
coding standards, performance, and security.
```

No "background" wording was used. Claude still:

1. Announced it would launch the three review agents **in parallel**
2. Started them (`/agents` → **Running** shows 3 local agents)
3. Let you keep chatting in the main session (e.g., *"Explain this project"*)
4. Notified you as each finished
5. Produced a **combined summary** with sections for coding standards, performance and security

> [!success] Results from the demo
> Processed in about **3 minutes**; without sub-agents the instructor estimates roughly **10 minutes**, plus worse context management in a single session.

---

## 7. Official Docs Deep Dive

Docs path: **Build with Claude Code → Agents → Create custom sub-agents**.

### Built-in sub-agents

Claude uses these automatically when appropriate. They inherit the parent's permissions with extra tool restrictions.

| Sub-agent | Model | Tools | Purpose |
|---|---|---|---|
| **Explore** | Haiku (fast, low latency) | Read-only | File discovery, code search, codebase exploration, keeps results out of main context |
| **Plan** | Inherits from main | Read-only | Codebase research during **plan mode** (prevents infinite nesting) |
| **General-purpose** | (per docs) | (per docs) | Complex multi-step tasks needing both exploration **and** action |
| **Other helpers** | - | - | e.g., a *status line setup* agent and a *Claude Code guide* agent (answers questions about Claude Code features). The list may grow |

> [!note]
> You've been using sub-agents indirectly all along: Claude may delegate to these behind the scenes.

### Creating & managing

```bash
# Inside a session
/agents              # view, create, edit, delete; see which agents are active when duplicates exist

# From the command line, list configured sub-agents without starting a session
claude agents
```

Creating via `/agents` is the recommended way, but you can also add the Markdown file directly.

### Scope priority

| Priority | Scope | How it's set |
|---|---|---|
| 1 (highest) | **Organization** (managed settings) | Admins deploy via managed settings for all employees |
| 2 | **CLI flag** (current session only) | `claude --agents '<JSON>'` |
| 3 | **Project** | `.claude/agents/` in the project |
| 4 | **User** | In your user directory; available across projects |
| 5 (lowest) | **Plugins** | Agents provided by installed/enabled plugins |

**Example: `--agents` CLI flag** (two agents; the second omits optional `tools` and `model`):

```bash
claude --agents '{
  "code-reviewer": {
    "description": "Reviews code for quality and best practices",
    "prompt": "You are a senior code reviewer...",
    "tools": ["Read", "Grep", "Glob"],
    "model": "sonnet"
  },
  "debugger": {
    "description": "Debugging specialist for errors and test failures",
    "prompt": "You are an expert debugger..."
  }
}'
```

### Front matter fields

| Field | Required? | Purpose |
|---|---|---|
| `name` | ✅ | Sub-agent name |
| `description` | ✅ | When Claude should delegate to it |
| `tools` | Optional | Tools the sub-agent may use |
| `disallowedTools` | Optional | Tools to deny (removed from inherited/specified list) |
| `model` | Optional | Which model to use |
| `permissionMode` | Optional | Permission mode for the agent |
| `maxTurns` | Optional | Limit on turns |
| `skills` | Optional | Skills to load into the agent's context **at startup** (full content injected). Sub-agents **don't inherit** skills from the parent |
| `mcpServers` | Optional | MCP servers scoped to this agent (inline config, or reference by name if already configured) |
| `hooks` | Optional | Hooks scoped to the agent |
| `memory` | Optional | Persistent memory |
| `background` | Optional | Whether it can be invoked in the background |
| `effort` | Optional | Effort level while this agent is active |
| `isolation`, `color`, `initialPrompt` | Optional | Isolation mode, UI color, initial prompt |

> [!warning] Check exact spellings
> The transcript describes these by name aloud; confirm the exact field keys in the official docs before using them.

### Example: scoping an MCP server to a sub-agent

```markdown
---
name: browser-tester
description: Tests features in a real browser
mcpServers:
  - playwright:
      type: stdio
      command: npx
      args: ["-y", "@playwright/mcp@latest"]
---
```

If the MCP server is already configured (e.g., in `.mcp.json`), reference it by **name** instead of repeating the config.

### Example: hooks inside a sub-agent (db-reader)

The docs' `db-reader` agent uses the **bash** tool and a **PreToolUse** hook:

- **Event:** `PreToolUse`, **matcher:** `Bash`
- **Hook type:** `command`, which runs a shell script before each bash call
- **Script logic:** if the agent tries to run any SQL **other than SELECT**, the action is blocked

This enforces a **read-only database** policy at the agent level.

---

## 8. Common Patterns

> [!example] 1. Isolate high-volume operations
> Running tests, fetching docs or processing logs produces huge output. Delegate to a sub-agent: verbose output stays in its context; only the relevant summary returns.

> [!example] 2. Run parallel research
> For **independent** investigations, spawn several sub-agents at once.
> *"Research the authentication, database and API modules in parallel using separate sub-agents."* Each explores its area, then Claude synthesizes. Works best when the research paths don't depend on each other.

> [!example] 3. Chain sub-agents
> For multi-step workflows, run sub-agents **in sequence**; Claude passes relevant context from one to the next.
> *"Use the code-reviewer sub-agent to find performance issues, then use the optimizer sub-agent to fix them."*

The docs end with ready-made examples (code reviewer, debugger, database query validator). Try building those too.

---

## 9. Agent Teams

Docs: linked from the sub-agents page as **Run agent teams** ("orchestrate teams of Claude Code sessions").

**Idea:** coordinate multiple Claude Code instances. One session is the **team lead**: it assigns tasks, coordinates and synthesizes results. Teammates are sub-agent-like instances, each with **its own context window**, but unlike plain sub-agents they **communicate with each other** and share a **task list**.

```mermaid
flowchart TD
    subgraph SUB[Sub-agents]
        MA[Main agent] --> S1[Sub-agent 1]
        MA --> S2[Sub-agent 2]
        S1 -.->|report| MA
        S2 -.->|report| MA
    end
    subgraph TEAM[Agent team]
        TL[Team lead] --> T1[Teammate 1]
        TL --> T2[Teammate 2]
        TL --> T3[Teammate 3]
        T1 <--> T2
        T2 <--> T3
        T1 <--> T3
        TASKS[(Shared task list)] --- T1
        TASKS --- T2
        TASKS --- T3
    end
```

Teammates can **claim additional tasks** when free ("I'll take this one; it's my area of expertise").

### Enabling the feature (experimental)

> [!warning] Experimental
> At the time of recording, agent teams were **experimental and disabled by default**. If the feature has since been fully released, you may not need this step. Follow the official docs.

1. Copy the sample configuration from the docs: an **environment variable** entry that enables agent teams.
2. Add it to your project's `settings.json` (in the demo: after `enabledPlugins` and before `hooks`, remembering the comma).
3. **Restart** the Claude Code session so the new env variable is picked up.

### Demo prompt

```text
Create an agent team to review the job portal codebase for bugs.
Spawn three teammates:
1. A security reviewer focused on auth, credentials and local storage security in <these two files>
2. A bug investigator tracing the employee job-application flow
3. A teammate focusing on coding standards
Have each teammate report findings to each other, then prepare a report.
Don't make any changes.
```

(The demo reuses the existing security, bug-investigator and coding-standards sub-agents, and leaves out the performance one.)

**What happened:**

- Claude launched **three agents in parallel** in the background; `/agents` shows them working, now **as a team**
- They exchanged findings and could redistribute work based on bandwidth
- Bug investigator finished first (10 findings), then waited on the other two before the full report
- The **team lead** (main session) compiled the combined output

---

## 10. Sub-Agents vs. Agent Teams

| Aspect | Sub-agents | Agent teams |
|---|---|---|
| **Context** | Own context window | Own context window |
| **Communication** | Report results **to the main agent only**; never talk to each other | Teammates **message each other directly** |
| **Coordination** | Main agent manages all work | **Shared task list**, self-coordinated; teammates claim work |
| **Best for** | Focused tasks where only the **result** matters | Complex work needing **discussion and collaboration** |
| **Token cost** | **Lower** (results summarized back) | **Higher** (each teammate is a separate Claude instance plus coordination overhead) |

> [!tip] Rule of thumb
> **Prefer sub-agents** if the task can be done without coordination between agents; it costs fewer tokens. Choose **agent teams** only when agents genuinely need to coordinate with one another, accepting the higher token consumption.

![[Pasted image 20261204220241.png]]
---

## Cheat Sheet

```text
/agents                              create / view / edit / delete sub-agents, see running ones
@agent-name <prompt>                 force a specific sub-agent
Ctrl+B                               push a running sub-agent to the background
"...in the background..."            ask Claude to run it in the background
```

```bash
claude agents                        # list configured sub-agents (no interactive session)
claude --agents '<JSON>'             # session-only sub-agents
```

### Remember

- Sub-agents = **specialists with their own context window**; only summaries come back.
- File format: **Markdown + front matter**; `name` and `description` are required.
- Give each agent **only the tools it needs** (read-only for reviewers).
- Pick the **model by task complexity**: Haiku for simple, Sonnet/Opus for complex, or inherit.
- Priority: **Organization > CLI flag > Project > User > Plugins**.
- Patterns: **isolate** noisy work, **parallelize** independent research, **chain** dependent steps.
- Agent teams add **inter-agent communication** at a **higher token cost**; experimental, so check the docs.

---

## Related Notes

- [[Claude Code MCP and Loop Tutorial]]
- [[Claude Code Hooks]]
- [[Claude Code Skills]]
- [[Claude Code Context Window Management]]

> [!note] Source
> Based on course lectures 52-56: *Intro to Claude Code Sub-Agents*, *Bug-Investigator Sub-Agent*, *3 Sub-Agents Review Your Code Simultaneously*, *Official Docs Explained*, *Agent Teams*. Exact field names, environment variables and feature status should be confirmed against the current official documentation.
