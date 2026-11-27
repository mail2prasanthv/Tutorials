---
title: "Claude Code: Rules, Auto Memory, Skills and Commands"
aliases: [Claude Code Rules, Claude Code Skills, Auto Memory, Section 31-39]
tags: [claude-code, rules, memory, skills, commands, context-management, udemy]
source: Udemy tutorial, lectures 31 to 39
date: 2026-11-27
status: draft
---

# 🧠 Claude Code: Rules, Auto Memory, Skills and Commands

> [!abstract] TL;DR
> Four ways to teach Claude your way of working, from always-on to on-demand:
> **CLAUDE.md** (always) → **Rules** (always, or only for matching files) → **Auto memory** (Claude's own notes) → **Skills** (loaded only when a task needs them).
> The goal: **keep the context window lean** while Claude stays consistent.

---

## 0. Lecture Map

| # | Lecture | Core idea |
| :-: | :-- | :-- |
| 31 | Rules | Split a giant CLAUDE.md into modular files |
| 32 | Demo: rules | `.claude/rules/`, always-loaded vs path-scoped |
| 33 | Auto memory | Claude's personal notebook |
| 34 | Demo: auto memory | Watching `MEMORY.md` get written |
| 35 | Skills intro | Expertise loaded only on demand |
| 36 | Skills docs | Front matter fields, substitutions, bundled skills |
| 37 | Demo: custom skill | `analyze-issue` with dynamic context |
| 38 | `context: fork` | Run a skill in an isolated sub-agent |
| 39 | Commands to skills | Legacy `.claude/commands/` and migration |

> [!info] Demo project
> Same public repo as before (`jobportal-ui`). Changes for this section live on a branch named **`skills`**. The rule and skill files are available in the repo to copy.

---

## 1. Rules: From One Giant CLAUDE.md to a Modular System (Lectures 31 to 32)

### The problem

A CLAUDE.md that grows to 400 lines mixes React, API, database migration, security and testing rules.

- Editing a React component still loads the **migration and security** rules.
- Writing SQL still loads the **React** rules.
- You cannot delete anything because it is all important, so the context gets **bloated**.

### The solution: rules

Rules are **simple markdown files**, one concept per file, stored in:

| Scope | Location |
| :-- | :-- |
| Project (most common) | `.claude/rules/` |
| All your projects | `~/.claude/rules/` |

```text
.claude/rules/
├── code-style.md
├── testing.md
├── security.md
├── api.md
├── react.md
└── database/
    ├── migration.md
    └── sql.md
```

### Two types of rule

| Type                 | How to create                          | When loaded                                                                               |
| :------------------- | :------------------------------------- | :---------------------------------------------------------------------------------------- |
| 🔵 **Always loaded** | **No front matter**, just instructions | Every session                                                                             |
| 🟢 **Path-scoped**   | Front matter with `paths:` globs       | **On demand**, when Claude reads files matching the globs("src/api/**", src/handlers/**") |

```markdown
---
description: API design rules
paths:
  - "src/api/**"
  - "src/handlers/**"
---
- Validate every request body...
```

> [!tip] Details
> - `description` is optional but **recommended** so Claude understands the file's purpose (otherwise it infers from the body).
> - You can list **any number** of path patterns.
> - Order of `paths` and `description` in the front matter does not matter.

### Benefits

1. **Modularity**: easy to maintain, small files to edit.
2. **Smarter context**: a session touching only DB scripts loads universal rules plus DB rules, **not** API or React rules.

| | Old way | New way |
| :-- | :-- | :-- |
| CLAUDE.md | 400 to 500 lines, always competing for attention | ~50 lines |
| Instructions | One tangled file | e.g. 5 rule files of ~50 lines |
| Active at once | Everything | ~100 lines (CLAUDE.md + one relevant rule) |

> [!note] Not a fixed formula
> Load as many rule files as you like, for example one common rule plus two relevant ones.

### What goes where

| Put in **CLAUDE.md** | Put in **rules** |
| :-- | :-- |
| Universal, every-session guidance | File-type specific coding patterns |
| Commands, repository structure | Framework-specific guidelines |
| | Security rules for sensitive directories |
| | Test-writing conventions |
| | Migration safety rules, API design guidelines |

### Demo (lecture 32)

1. CLAUDE.md in the demo had **150+ lines**. The author deleted everything after **commands and repository structure**.
2. Created `.claude/rules/` and added these rule files:

| Rule file | Scope |
| :-- | :-- |
| `architecture.md` | Always loaded |
| coding standards | Always loaded |
| git conventions | Always loaded |
| `data-layer.md` | Path-scoped: services, context, data folders |
| routing and roles | Path-scoped: routing and role files |
![[Pasted image 20261127190837.png]]



3. Start a session and run **`/memory`** to verify what loaded.

```mermaid
flowchart TD
    S["Session starts"] --> A["Project CLAUDE.md"]
    S --> B["Rules with NO paths: architecture, coding standards, git conventions"]
    S --> C["Auto memory"]
    W["Claude reads a file under services/ or context/"] -.-> D["Path-scoped rule loads: data-layer"]
```

> [!success] What `/memory` showed
> Auto memory (on), a parent-folder CLAUDE.md, **project memory**, and the **three always-loaded rules**. The two path-scoped rules were **not** loaded yet.

> [!warning] Startup warnings
> If a rule file has problems, Claude shows warnings when the session starts.

---
![[Pasted image 20261127191227.png]]

## 2. Auto Memory: Claude's Personal Notebook (Lectures 33 to 34)

### The problem

You spend 20 minutes explaining: Vite build tool, test folder, named exports over default, dev server on port 5173. Next day, a new session has **zero memory**, like a colleague with nightly amnesia.

### The idea

**Auto memory** lets Claude **silently take notes for itself** (build commands, debugging tricks, style preferences, architecture decisions) and reuse them in later sessions. It is **on by default**.

### CLAUDE.md vs auto memory

| | CLAUDE.md (and rules) | Auto memory |
| :-- | :-- | :-- |
| Written by | **You** (the developer) | **Claude** |
| Content | Rules and instructions to follow | Claude's learnings and observations |
| Shared with team | ✅ via the repo | ❌ **Local to your machine** |
| Analogy | 📘 Textbook | 📓 Student's personal notebook |
| Example | "Use named exports" | "Build command is `pnpm build`" |

### Where it lives

```text
~/.claude/projects/<project-name>/memory/
├── MEMORY.md        ← index (what gets loaded)
├── debugging.md     ← topic files, referenced from MEMORY.md
└── patterns.md
```

- The project path comes from your **git repository**: **all branches, worktrees and subdirectories share one memory**. One notebook per project, not per branch.
- Outside a git repo, Claude uses the **project root directory name**.
- Visual cues in a session: **"writing memory"** (saving) and **"recalled memory"** (reading).

### The three memory layers

| Layer | Analogy | Persists across sessions? |
| :-- | :-- | :-: |
| CLAUDE.md (plus rules) | 🏢 Company handbook | ✅ |
| Auto memory (`MEMORY.md`) | 📝 Sticky notes on the monitor | ✅ |
| Session memory | 💬 Where you left off in the meeting | via `--continue` / `--resume` |

> [!tip] Strongest setup
> Combine all three: **CLAUDE.md for authority**, **auto memory for learnings**, **session memory for recent context**.

![[Pasted image 20261127193323.png]]
### Controls

| Action | How |
| :-- | :-- |
| Open control panel | `/memory` (toggle auto memory, list loaded CLAUDE.md files, open the memory folder) |
| Toggle in settings | A boolean key in `settings.json` (project or `~/.claude`), `true` enables, `false` disables |
| Disable with env var | `CLAUDE_CODE_DISABLE_AUTO_MEMORY=1` (ideal for **CI/CD**) |
| Custom storage folder | A directory setting in `settings.json` |
| Save something explicitly | "Remember that we use pnpm not npm" |

> [!warning] Exact key names
> The lecture spoke the settings keys aloud. The docs list them as `autoMemoryEnabled` and `autoMemoryDirectory`, but verify in the official docs for your version.

When you say "remember...", Claude decides whether to write to **CLAUDE.md** or **auto memory**. You can be explicit: "save this to CLAUDE.md" or "...to auto memory".

### ⚠️ Limits

> [!bug] 200-line rule
> Only the **first 200 lines of `MEMORY.md`** load at session start. Claude moves details into **topic files** (like `debugging.md`), which are read **only when needed**.
> CLAUDE.md, by contrast, always loads **in full** (keep it short anyway for accuracy).

> [!tip] Housekeeping
> **At least monthly**, open the memory folder and review, edit or delete what Claude saved.

### Demo (lecture 34)

1. Run `/memory`: shows the toggle, **project memory**, **rules**, **user memory** (`~/.claude/CLAUDE.md`, empty if absent), and the **auto-memory folder** (empty at first).
2. Prompt: *"note that we use tabs for indentation, not spaces"*.
3. Press **Ctrl+O** to see the detailed log: Claude **searched for `MEMORY.md`**, did not find it, then **wrote new memory files**.
4. Result: `MEMORY.md` (short index plus a one-line description) pointing to a second file whose **front matter** has `name`, `description`, `type: feedback`, plus **why** ("the user explicitly stated this is the project's convention").

```mermaid
sequenceDiagram
    participant U as You
    participant C as Claude Code
    participant M as Memory folder
    U->>C: "Note that we use tabs, not spaces"
    C->>M: Search MEMORY.md
    M-->>C: Not found
    C->>M: Write MEMORY.md + feedback file
    C-->>U: Confirms the note
    Note over U,C: Next session
    C->>M: Load first 200 lines of MEMORY.md ("recalled memory")
```

---

## 3. Skills: Expertise Loaded Only When Needed (Lecture 35)

### Why CLAUDE.md and rules are not enough

Say you want Claude to **generate a PowerPoint** or **clean a CSV into an Excel report**. That has nothing to do with React rules, and **path scoping cannot help** (no code files involved).

- Put those instructions in CLAUDE.md → they **bloat every session**, even when you just edit a component.
- Put them in each prompt → **inconsistent output** every time you re-type them.

> [!example] Analogies
> - 🏥 **Hospital:** CLAUDE.md and rules = rules for *every* doctor (wash hands). A **skill** = the **cardiologist** you call only for heart surgery.
> - 📱 **Phone apps:** The phone knows each app's **name and icon**; the app loads only when you **tap** it.
> - 🧰 **Toolbox:** CLAUDE.md = carrying the chainsaw and welding kit to fix a leaky tap.

### Progressive disclosure (Anthropic's term)

```mermaid
sequenceDiagram
    participant C as Claude Code
    participant S as Skills folder
    Note over C,S: Session start
    C->>S: Read ONLY name + description of each skill
    Note over C: Prompt arrives: "analyze issue 123"
    C->>C: Decide: a skill matches
    C->>S: Load full SKILL.md, scripts, references
    C->>C: Follow the instructions
```

> The "menu" is always shown; the "meal" is served only when ordered.

### Definition

> **Skills** extend what Claude Code can do. Create a `SKILL.md` with instructions, and Claude uses it **automatically when relevant**, or you run it manually with **`/skill-name`**.

- New capabilities are **not limited to coding**: PowerPoint, data processing, specialised workflows, MCP-based tasks.
- Skills give **consistent output** for repeated tasks.
- Based on the open **Agent Skills** standard; Claude Code adds **invocation control, sub-agent execution and dynamic context injection**.

### Create a skill in 3 steps

```text
.claude/skills/analyze-issue/SKILL.md     ← project level
~/.claude/skills/analyze-issue/SKILL.md   ← user level (all projects)
```

1. Create a folder named after the skill, then a **`SKILL.md`** inside.
2. Add **front matter** (`name`, `description`) and **instructions** in the body.
3. **Test it**:
   - **Automatic:** "analyze the issue 123" → Claude matches the description.
   - **Manual:** `/analyze-issue 123`.

> [!note] Name defaults
> If `name` is omitted, the **folder name** becomes the skill and slash command name.

---

## 4. Inside the Skills Docs (Lecture 36)

### Standard adopted widely

Agent Skills are supported by Cursor, GitHub Copilot, Gemini CLI, Claude Code and more, so skills are **reusable across tools**. Later in the course, skills will be **assigned to sub-agents** (for example, one skill per banking domain: clients, fraud, payments).
![[Pasted image 20261127200215.png]]

### Bundled skills (built in)

| Skill | What it does |
| :-- | :-- |
| `/debug [description]` | Troubleshoots your **current session** by reading the session debug log |
| `/simplify [focus]` | Reviews recently changed files for reuse, quality and efficiency, then **fixes** them; spawns **3 review agents in parallel** |
| `batch`, `claude-api`, `loop` | Also bundled; see the docs |

> [!tip] Check the bundled list **before** building your own.

### Front matter fields

| Field | Purpose |
| :-- | :-- |
| `name` | Display name and slash command; should match the folder; defaults to folder name |
| `description` | **Important**: what it does and when to use it (this is what Claude reads at startup) |
| `argument-hint` | Autocomplete hint, e.g. `[issue-number]` |
| `disable-model-invocation` | `true` = Claude **cannot** auto-load it; only you can invoke it |
| `user-invocable` | `false` = you **cannot** run it via slash command |
| `allowed-tools` | Tools allowed while the skill runs |
| `model` | Model to use |
| `context` | `fork` = run in a **separate sub-agent context** |
| `agent` | With `fork`: `explore`, `plan`, `general-purpose`, or a **custom agent** |
| `hooks` | Hooks scoped to the skill's lifecycle (later section) |

> [!warning] Fields change
> New fields may be added or removed over time. Always check the official page: **Extend Claude with skills**.

### Substitutions inside the body

| Placeholder | Meaning |
| :-- | :-- |
| `$ARGUMENTS` | Everything the user passed |
| `$ARGUMENTS[0]`, `$0`, `$1`... | The nth argument |
| `${CLAUDE_SESSION_ID}` | Current session ID |
| Skill directory variable | Folder containing `SKILL.md` (spoken as `CLAUDE_SKILL_DIRECTORY`; confirm exact name in the docs) |

> [!example] Docs example
> A `session-logger` skill writes the user's arguments to a log file named with `${CLAUDE_SESSION_ID}`.

---

## 5. Demo: Build the `analyze-issue` Skill (Lecture 37)

**Goal:** given an issue number, Claude reads the GitHub issue, explores the repo and writes an **implementation-ready technical spec**.

### Skeleton

```markdown
---
name: analyze-issue
description: Fetch a GitHub issue, explore the repository and generate an implementation-ready technical specification file.
argument-hint: [issue-number]
user-invocable: true
disable-model-invocation: false
allowed-tools: Read, Grep, Glob
---

## Dynamic context
- Repository remote: !`git remote get-url origin`
- Current branch: !`git branch --show-current`
- Issue details: !`gh issue view $ARGUMENTS --json title,body,labels,assignees,comments,state,milestone`

## Role
Senior software engineer. Base decisions strictly on repository evidence and the issue discussion.

## Workflow
1. Gather issue details (already injected above; do NOT rerun gh issue view).
2. Explore the codebase.
3. Write specs/issue-<n>-spec.md (mkdir specs if missing). Output only the path + 3-4 line summary.
```

> [!info] Syntax note
> The lecture describes a `!` followed by a shell command. In the docs this is written `!` + backticks around the command. Confirm the exact syntax for your version.

### Dynamic context (the clever part)

- Commands written with `!` run **before** Claude sees the skill (pre-processing).
- Their **output replaces the command text** in the instructions.
- Claude is **not made to discover** the repo URL, branch or issue itself, so it **saves tokens**.
- You still get a permission prompt to approve these commands.

### Spec template used

Issue overview (title, description, labels, priority) → Problem analysis → Proposed solution → Step-by-step implementation → Verification strategy (unit, integration, manual) → Files to modify / new files / utilities to reuse → Acceptance criteria → Out of scope. Plus behavior guidelines (safety, complexity).

### Run it

| Step | Detail |
| :-- | :-- |
| 1 | **Restart** the session so the new skill is discovered |
| 2 | Type `/analyze-issue 9` (autocomplete shows the argument hint) |
| 3 | Approve the dynamic-context commands, then approve file creation |
| 4 | Result: `specs/issue-9-spec.md` |
| 5 | Automatic mode: type **"analyze the issue 5"**; Claude asks permission to **use the skill** |

> [!success] Best practice
> Before fixing an issue, **generate a spec first**, review it, then give the spec to Claude to implement.

---

## 6. `context: fork`: Run a Skill in an Isolated Sub-Agent (Lecture 38)

```yaml
---
name: feature-guide
description: Explain how a job portal feature works end to end
context: fork
agent: explore
---
```

| Aspect | Behavior |
| :-- | :-- |
| Execution | A **new isolated context** (sub-agent) |
| Prompt | The skill content becomes the sub-agent's task |
| History | Sub-agent has **no access** to your conversation history |
| Environment | `agent` sets model, tools and permissions |
| Return | Only a **summary of results** comes back to the main chat |
| Benefit | Main context **never bloated** by exploration work |

**Valid `agent` values:** `explore` (read-only, optimised for codebase exploration), `plan`, `general-purpose`, or a **custom agent**. If you omit `agent` with `fork`, **`general-purpose`** is used.

```mermaid
sequenceDiagram
    participant Main as Main conversation
    participant Sub as Forked sub-agent (explore)
    Main->>Sub: Skill content as prompt (no chat history)
    Sub->>Sub: Glob, grep, read files, trace data flow
    Sub-->>Main: Summary only
```

### Demo: `feature-guide`

- `/feature-guide admin functionalities` explains a feature **end to end** (UI component, context, service, data layer).
- Output structure: feature name, what it does, user flow, key files, data flow diagram, state and storage, how to extend.
- No save-to-file instruction, so it **printed in the terminal**.

> [!tip] Skill ideas
> Turn **repetitive tasks** into skills. Example: a **daily stand-up status** skill that reads your git log and writes your update.

### Skill folder anatomy

```text
my-skill/
├── SKILL.md        ← required: instructions (the "general approach")
├── scripts/        ← Python/bash for deterministic steps
├── references/     ← docs, API guidelines (specialised knowledge)
└── assets/         ← templates, images (raw materials)
```

> [!note]
> The two demo skills kept templates inside `SKILL.md`, but you can move them into supporting folders and link to them.

---

## 7. CLAUDE.md vs Rules vs Skills

| | **CLAUDE.md** | **Rules** | **Skills** |
| :-- | :-- | :-- | :-- |
| Tells Claude... | **How to behave** | **How to behave** (scoped) | **How to handle a task** |
| Nature | Passive context | Passive guidelines | **Active playbook** |
| Purpose | General project context | File-scoped guidelines | Task-specific workflows |
| Analogy | Onboarding document | Coding standards handbook | Playbook |
| Loaded | **Always**, whole file | Always, or when path matches | Only when task matches or you invoke it |
| Triggered by | Automatic | Automatic | **You** (`/name`) or Claude (auto-discovery) |
| Structure | Single file | Files in a directory | Directory with `SKILL.md` + supporting files |
| Priority | High | High | Lower until triggered, then high |
| Token cost | 🔴 Highest | 🟡 Always or on demand | 🟢 Lowest |

**Context window at session start**

| | Loaded |
| :-- | :-- |
| CLAUDE.md | Full content, every prompt |
| Skills | **Metadata only** (name + description) |
| Skills with `disable-model-invocation: true` | **Nothing** (not even metadata) until you invoke it |

> [!example]
> With **100 skills**, only 100 short descriptions load. If you use **2**, only those 2 load fully.

```mermaid
flowchart TD
    Q{"What are you adding?"} -->|"Universal project facts, commands, structure"| A["CLAUDE.md"]
    Q -->|"Standards for certain files or folders"| B["Rule (path-scoped)"]
    Q -->|"Repeatable procedure or workflow"| C["Skill"]
    Q -->|"Something Claude should learn on its own"| D["Auto memory"]
```

---

## 8. Slash Commands to Smart Skills (Lecture 39)

### What commands were

A **single markdown file** in `.claude/commands/`. The filename becomes the slash command (`review.md` gives `/review`). No required structure; front matter optional.

### Status: legacy

> [!warning] Deprecated in favour of skills
> Custom commands have been **merged into skills**. `.claude/commands/review.md` and `.claude/skills/review/SKILL.md` both create `/review` and work the same way. **If both exist, the skill wins.** Existing commands still work, but new work should use **skills**, and support may be removed later.

| | Commands | Skills |
| :-- | :-: | :-: |
| Single markdown file | ✅ | Directory with `SKILL.md` |
| Supporting files (templates, scripts, references) | ❌ | ✅ |
| Claude auto-discovers and invokes | ❌ (user only) | ✅ |
| Sub-agent execution (`context: fork`) | ❌ | ✅ |
| Invocation control fields | ❌ | ✅ |

**Why study commands anyway?** Enterprise codebases built before skills still use them. Skills exist because every vendor had its **own name and format**, and Agent Skills standardised them.

### Demo: `investigate-change` ("git forensics")

File: `.claude/commands/investigate-change.md`. Role: *git forensic investigator*.

| Step | Action |
| :-: | :-- |
| 1 | Validate the git repository |
| 2 | Resolve the target (file path, line range, function name or snippet; state the interpretation) |
| 3 | Run `git blame` analysis |
| 4 | Build the change timeline |
| 5 | Identify key authors and ownership |
| 6 | Analyse commit messages for context |
| 7 | Generate the report file |
| 8 | Print a terminal summary |

Run (after restarting the session):

```text
/investigate-change Footer.jsx:171-182
```

Output: `change-investigation-report` with target, unique authors, commit counts, dates, author breakdown (two `user.name` values, same email), **timeline with commit IDs**, **line-by-line blame**, and linked tickets (the fix traced to an earlier issue).

> [!tip] Side question without interrupting Claude
> Use **`/btw`** ("by the way") to ask a quick aside while Claude is working.

---

## 9. Master Cheat Sheet

| Goal | Do this |
| :-- | :-- |
| See what is loaded | `/memory` |
| Always-on rule | `.claude/rules/x.md` with **no** front matter |
| File-scoped rule | Add `paths:` globs in front matter |
| Disable auto memory | `/memory` toggle, settings key, or `CLAUDE_CODE_DISABLE_AUTO_MEMORY=1` |
| Make Claude remember | "Remember that..." / "Save this to auto memory" |
| New skill | `.claude/skills/<name>/SKILL.md` (restart session) |
| Run a skill | `/<name> <args>` or just describe the task |
| Stop Claude auto-invoking | `disable-model-invocation: true` |
| Stop manual invoking | `user-invocable: false` |
| Isolate a skill's work | `context: fork` + `agent: explore` |
| Inject live data | `!` + command in the body (dynamic context) |
| Side question | `/btw` |

### Golden rules

- ✅ Keep **CLAUDE.md short**: only universal facts.
- ✅ Move scoped guidance into **path-scoped rules**.
- ✅ Turn **repeatable workflows** into **skills** with a precise `description`.
- ✅ Let **auto memory** run, and **review it monthly**.
- ✅ Prefer **skills over commands** for anything new.
- ✅ Use `context: fork` for heavy exploration to protect the main context.

---

## 10. Screenshots to Capture

> [!todo]
> - ![[memory-command-loaded-rules.png]]: `/memory` showing three rules loaded
> - ![[rules-folder-structure.png]]: `.claude/rules/` tree
> - ![[auto-memory-writing.png]]: "writing memory" message and Ctrl+O log
> - ![[memory-md-index.png]]: generated `MEMORY.md` and feedback file
> - ![[skill-md-frontmatter.png]]: `analyze-issue` front matter
> - ![[skill-autocomplete-hint.png]]: argument hint in the slash menu
> - ![[spec-output.png]]: generated `issue-9-spec.md`

---

## 11. Self-Quiz

1. What happens to a rule file that has **no front matter**?
2. Which rule type loads **on demand**, and what triggers it?
3. Who writes CLAUDE.md, and who writes auto memory? Which one is shared with the team?
4. How many lines of `MEMORY.md` load at session start?
5. What is **progressive disclosure** in skills?
6. Which front matter setting prevents Claude from loading a skill by itself?
7. What does `context: fork` change, and which `agent` is the default?
8. What is **dynamic context** in a skill, and why does it save tokens?
9. If a command and a skill share the same name, which wins?

<details>
<summary>Answers</summary>

1. It is **always loaded** in every session.
2. **Path-scoped rules** (with `paths:` globs); loaded when Claude reads matching files.
3. You write CLAUDE.md (shared via the repo); **Claude** writes auto memory (**local only**).
4. The **first 200 lines**.
5. Claude loads only each skill's **name and description** at startup, and the full content **only when needed**.
6. `disable-model-invocation: true`.
7. The skill runs in an **isolated sub-agent** without chat history and returns only a summary; default agent is **`general-purpose`**.
8. Shell commands run **before** the skill is given to Claude and their output is injected, so Claude does not spend turns discovering that information.
9. The **skill**.

</details>

---

## 12. Practice Exercises

- [ ] Split your CLAUDE.md: keep commands and structure, move the rest into 3 rule files (one path-scoped).
- [ ] Run `/memory` and confirm which rules loaded; then edit a matching file and check again.
- [ ] Tell Claude *"note that we use tabs, not spaces"*, press **Ctrl+O**, and inspect the memory folder.
- [ ] Create `analyze-issue` (or a stand-up status skill) with a `description` and one `!` dynamic-context command.
- [ ] Invoke it **manually** and **automatically**, and compare the results.
- [ ] Create a `context: fork` skill with `agent: explore` and note how little lands in your main context.
- [ ] Migrate one legacy `.claude/commands/*.md` file into a skill.

---

## Related Notes

- [[Claude Code - GitHub Integration]]
- [[Claude Code - GitLab Integration]]
- [[CLAUDE.md]]
- [[Context Window]]
- [[Subagents]]
- [[Agent Skills]]
- [[Hooks]]
