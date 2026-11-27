# Mastering Claude Code: Setup, Modes, Permissions & Customization

Welcome to the ultimate guide on **Claude Code**—Anthropic’s terminal-first, agentic coding assistant. Unlike traditional chatbots where you endlessly copy and paste code snippets, Claude Code acts as an autonomous team member that lives in your terminal and IDE. It can read your entire codebase, edit files, run shell commands, interact with your browser/database, and open GitHub pull requests.

## What Is a Coding Assistant?

A coding assistant is an **AI-powered pair programmer** that works alongside you across your entire development workflow. Rather than just answering isolated questions, it actively understands your codebase, suggests fixes, and automates repetitive tasks—such as:

* Creating pull requests and pushing code to GitHub
* Running and testing application scenarios
* Debugging issues and refactoring existing logic

### The Shift: Manual Grinding vs. Working with Claude Code

Whether you are a **Developer**, **QA Engineer**, **DevOps Engineer**, or **Business Analyst**, the daily workflow changes dramatically:

| Without Claude Code | With Claude Code |
| :--- | :--- |
| Late nights with dozens of open browser tabs | Describe what you need in **plain English** |
| Running on too much coffee while stuck on a blocker | Claude Code handles the heavy lifting in the background |
| Manually wiring repetitive boilerplate and Git steps | Enjoy a single cup of coffee peacefully while tasks finish |

> **Think of Claude Code as a set of engineering superpowers:** it helps you write, debug, and ship faster so you can focus your energy on the architecture and problems that actually matter.

---

## 1. Installation & Authentication

Claude Code is built **terminal-first**, meaning it runs directly inside your operating system's command line (and integrates seamlessly into IDEs like VS Code).

### Prerequisites

* Basic programming knowledge (Python, JavaScript, Java, etc.) and comfort with basic terminal/Git commands.
* A paid Claude subscription (Pro, Max, Team, or Enterprise) or an Anthropic API / Cloud provider account (AWS Bedrock, Google Vertex AI, Microsoft Foundry).

### Step-by-Step Setup

1. **Install Claude Code** via your terminal using the official installer for your OS:
   * **macOS / Linux (Homebrew):**
     ```bash
     brew install claude-code
     ```
   * **macOS / Linux (cURL):**
     ```bash
     curl -fsSL https://claude.ai/install.sh | bash
     ```
   * **Windows (WinGet):**
     ```powershell
     winget install Anthropic.ClaudeCode
     ```
2. **Verify Installation:**
   ```bash
   claude --version
   ```
3. **Start a Session & Authenticate:**
   Navigate to any project folder and type:
   ```bash
   claude
   ```
   Inside the session, run `/login`, select your billing method (e.g., Claude Subscription), and authorize the browser popup. To exit a session at any time, run `/exit`.

---

## 2. How to Communicate with Claude Code

There are three primary ways to interact with Claude Code: **CLI Commands**, **Slash Commands**, and **Special Notations**.

```mermaid
graph TD
    A[Communicating with Claude Code] --> B[CLI Commands<br/>Before Session Starts]
    A --> C[Slash Commands<br/>Inside Active Session]
    A --> D[Special Notations<br/>Inline Shortcuts]
    
    B --> B1["claude -p 'query' (Headless)"]
    B --> B2["claude -c (Continue last)"]
    B --> B3["claude --model sonnet"]
    
    C --> C1["/init (Create CLAUDE.md)"]
    C --> C2["/model (Switch AI model)"]
    C --> C3["/permissions & /config"]
    
    D --> D1["@filename (Direct file context)"]
    D --> D2["!command (Run shell directly)"]
    D --> D3["#note (Save to memory)"]
```

### A. CLI Commands (Before Session Starts)
| Command | Description |
| :--- | :--- |
| `claude` | Starts a new interactive session. |
| `claude "explain this project"` | Starts a session and immediately executes the prompt. |
| `claude -p "query"` | **Headless / Print Mode:** Runs a single query, prints the result, and exits immediately (great for CI/CD scripts). |
| `claude -c` | **Continue:** Resumes your most recent session right where you left off. |
| `claude --model <name>` | Starts a session using a specific model (e.g., `opus`, `sonnet`, `haiku`). |

### B. Slash Commands (Inside a Session)
Any command starting with `/` controls the session itself:

| Command                            | Purpose & Usage                                                                                                               |
| :--------------------------------- | :---------------------------------------------------------------------------------------------------------------------------- |
| **`/login`** & **`/logout`**       | Manage your Anthropic authentication.                                                                                         |
| **`/model`**                       | Switch between available Claude models mid-session (use **Sonnet** for fast/simple tasks, **Opus** for complex architecture). |
| **`/voice`**                       | Toggle voice mode (hold the **Spacebar** to speak prompts 3x faster than typing).                                             |
| **`/init`**                        | Scans your codebase and generates a starter `CLAUDE.md` file.                                                                 |
| **`/config`** & **`/permissions`** | Open interactive settings and security menus.                                                                                 |
| **`/exit`**                        | Close the current session (displays a Session ID you can resume later).                                                       |

### C. Special Notations (Time & Token Savers)
| Symbol  | Shortcut Type           | How It Works & Benefit                                                                                                                                                                   |
| :------ | :---------------------- | :--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **`@`** | **File/Folder Mention** | Type `@src/main.py` to feed a file directly into Claude’s context without making it waste time and tokens searching your directory.                                                      |
| **`!`** | **Bash/Shell Mode**     | Type `!git status` or `!pwd` to execute shell commands directly on your OS. It bypasses the AI model (saving tokens) while adding the command output to Claude's conversation awareness. |
| **`#`** | **Memory Shortcut**     | Quickly add a persistent note or rule to Claude’s memory.                                                                                                                                |
|         |                         |                                                                                                                                                                                          |
*
![[Pasted image 20261127111022.png]]


---

## 3. Claude Code in VS Code (Native UI vs. Terminal)

While you can run Claude Code in a standalone terminal, integrating it into **VS Code** unlocks real-time context awareness.

### Installing the Extension
1. Open VS Code Extensions (`Ctrl+Shift+X` or `Cmd+Shift+X`).
2. Search for **Claude Code for VS Code** (published by Anthropic) and click **Install**.

### Native UI vs. Terminal Experience
You can run Claude Code inside VS Code in two ways:

| Feature | Native UI (Chat Panel) | Terminal Experience (Recommended) |
| :--- | :--- | :--- |
| **Interface** | Graphical chat sidebar with buttons & file pills. | Classic CLI interface inside VS Code's integrated terminal. |
| **Feature Support** | Limited subset of slash commands; updates depend on VS Code extension releases. | **100% feature parity**; updates instantly via `claude update`. |
| **Visual Hints** | No visual indicator when entering `!` shell mode. | Clear visual banners for shell mode, modes, and shortcuts. |

> **Pro Tip:** To make VS Code launch Claude Code in the terminal by default when clicking the editor's top-right Claude icon, open VS Code Settings (`Cmd+,` or `Ctrl+,`), search for `Claude Code`, and check **"Launch Claude in the terminal instead of native UI"**.

### The IDE Superpower: Cursor & Selection Context
When using Claude Code inside VS Code, **your active cursor acts as live context**:
* Open `app.tsx` $\rightarrow$ Claude automatically knows you are looking at `app.tsx`.
* Highlight 8 lines of a buggy function $\rightarrow$ Claude automatically scopes your next prompt (e.g., *"Fix the performance issue here"*) to just those 8 highlighted lines.

---

## 4. Permission Modes (From Safe to YOLO)

Permission modes act like the **gears in a car**—you shift them depending on how much autonomy you want to give Claude Code during a task. Press **`Shift + Tab`** at any time during a session to cycle through active modes.

```mermaid
flowchart LR
    M1[Manual Mode<br/>Full Control] --> M2[Accept Edits<br/>Auto-edit files, ask for Bash]
    M2 --> M3[Plan Mode<br/>Read-only analysis & blueprint]
    M3 --> M4[Auto Mode<br/>AI Classifier vets safety]
    M4 --> M5[Don't Ask Mode<br/>Pre-approved rules only]
    M5 --> M6[YOLO Mode<br/>Bypass all checks]
    
    style M1 fill:#e1f5fe,stroke:#0288d1
    style M3 fill:#fff3e0,stroke:#f57c00
    style M4 fill:#e8f5e9,stroke:#388e3c
    style M6 fill:#ffebee,stroke:#d32f2f
```


| Permission Mode                           | Behavior & Approvals                                                                                                                            | Best Use Case & Launch Command                                                                           |
| :---------------------------------------- | :---------------------------------------------------------------------------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------------------- |
| **1. Manual Mode** *(Default)*            | Reads files freely, but asks for explicit approval before creating/editing files or running any shell command.                                  | Best for learning or working on sensitive code.                                                          |
| **2. Accept Edits Mode**                  | Creates, edits, and renames files automatically, but pauses to ask permission before running Bash/shell commands.                               | Ideal when working on a dedicated Git branch.                                                            |
| **3. Plan Mode**                          | Inspects your codebase and drafts a step-by-step architectural plan without modifying a single file.                                            | Best for reviewing and aligning on complex changes before execution.                                     |
| **4. Auto Mode**                          | A background **Classifier AI Model** evaluates each action—safe actions run automatically, while risky actions escalate to you.                 | Great balance of speed and automated safety checks.                                                      |
| **5. Don't Ask Mode**                     | Strictly executes only tools and commands pre-approved in your settings file, silently blocking everything else.                                | Great for automated scripts and CI/CD pipelines.<br>**Launch:** `claude --permission-mode dontAsk`       |
| **6. Bypass Permissions** *("YOLO" Mode)* | Gives Claude total freedom to edit files and run any shell command without asking.<br>⚠️ *Never run on a production machine without a sandbox!* | High-speed prototyping inside isolated sandboxes.<br>**Launch:** `claude --dangerously-skip-permissions` |
![[Pasted image 20261127115235.png]]
---

## 5. `CLAUDE.md` — Train Claude Once, Never Repeat Yourself

Every time you start a new Claude Code session, its short-term memory resets. Without context, Claude might invent unfamiliar folder structures, use `var` instead of `const`, or ignore your team's testing workflow.

**`CLAUDE.md`** is a Markdown onboarding guide placed in your project root. Claude automatically reads it at the start of every session.

### Generating & Structuring `CLAUDE.md`
Run `/init` inside your project session to let Claude auto-generate a baseline `CLAUDE.md`, then refine it to stay **concise (under 300 lines)**.

#### What to Include vs. Avoid
* **Include:** Tech stack & versions, project folder layout, exact build/test commands, architectural rules (e.g., *"Always use semantic HTML"*), and Git/PR conventions.
* **Avoid:** API keys/secrets (since this file is committed to Git), massive documentation dumps, or rules already enforced by linters.
* **Pro Tip:** Use `@` imports inside `CLAUDE.md` (e.g., `See @package.json for scripts`) to keep the file lean.

### `CLAUDE.md` File Hierarchy
| Location | Scope & Purpose |
| :--- | :--- |
| `~/.claude/CLAUDE.md` | **Global:** Applies to every project on your machine. |
| `./CLAUDE.md` | **Project (Shared):** Committed to Git so your whole team shares the same rules. |
| `./CLAUDE.local.md` | **Personal Override:** Add to `.gitignore` for your private local preferences. |
| `./src/auth/CLAUDE.md` | **Subdirectory:** Loaded on-demand only when Claude works inside that specific folder. |
## Understanding `CLAUDE.md`

**`CLAUDE.md` is a persistent onboarding guide and rulebook for your project that Claude Code automatically reads at the start of every session.**

Because every new Claude Code session starts with a blank slate (like a new developer joining your team on Day 1), `CLAUDE.md` prevents you from repeating your tech stack, coding conventions, build commands, and "do's and don'ts" over and over again.

---

### Does Claude Generate It Automatically?

**Not completely on its own—you trigger the initial generation, and then you refine it.**

| Step | Action | What Happens |
| :--- | :--- | :--- |
| **1. Trigger** | Run `/init` inside a session | Claude Code does not create `CLAUDE.md` silently in the background; you initiate it manually. |
| **2. Scan** | Automated codebase analysis | Claude inspects your folder layout, build tools, test frameworks, and existing patterns to generate a starter `CLAUDE.md`. |
| **3. Refine** | Manual customization | You edit the starter file (or write one from scratch) to add team-specific rules, architectural boundaries, and banned patterns. |

---

### When Should You Update `CLAUDE.md`?

Treat `CLAUDE.md` like living source code—commit it to Git so your whole team benefits, and update it in these situations:

1. **Right after running `/init`:** Add non-negotiable conventions (naming standards, error-handling rules, Git branching/PR workflows) and explicitly banned patterns.
2. **Whenever Claude makes a mistake or asks repetitive questions:** If Claude uses an outdated pattern or asks how to run tests, update `CLAUDE.md` to fix the root cause instead of repeating yourself in chat prompts.
3. **When your architecture, stack, or workflows change:** Update it whenever you adopt new libraries, reorganize folders, or modify build, test, and deployment commands.
4. **During periodic cleanups (pruning):** Keep the file concise—ideally **under 300 lines**. Regularly remove obsolete rules so critical instructions don't get buried in noise or consume too much of Claude's context window.
---

## 6. Configuration & `settings.json`

While permission modes act as temporary gears, **`settings.json`** is your permanent control panel.

### Configuration Scopes & Priority Order
If the same setting is defined in multiple places, Claude Code resolves conflicts using this exact priority hierarchy (from highest to lowest):

| Scope | Location | Purpose |
| :--- | :--- | :--- |
| **Managed** | `managed-settings.json` | Maintained inside ClaudeCode installation folder. Controlled by system administrators. Applies to everyone on the machine. Cannot be changed by users. Often used in company environments. Think of this as organization-level rules. |
| **User** | `~/.claude/settings.json` | Maintained inside the user home directory. Applies to all projects you work on. Only affects you. Not shared with teammates. Best for personal preferences. |
| **Project** | `.claude/settings.json` | Saved inside the project directory. Shared with everyone working on that project. Usually committed to Git. Useful when teams want consistent settings. |
| **Local** | `.claude/settings.local.json` | Saved inside the project directory. Exists only on your machine for a specific project. Not shared with others. Automatically ignored by Git. Perfect for temporary or experimental changes. |
```[cite: 2]
### Useful `settings.json` Properties
You can configure settings interactively via `/config` or edit `.claude/settings.json` directly:

```json
{
  "cleanupPeriodDays": 90,
  "language": "English",
  "env": {
    "IS_DEMO": "1"
  },
  "permissions": {
    "defaultMode": "acceptEdits"
  }
}
```
* `cleanupPeriodDays`: By default, Claude deletes session transcripts older than 30 days. Increase this (e.g., to `90` or `365`) to retain history longer.
* `env`: Inject environment variables or hide personal email/org headers (`"IS_DEMO": "1"`).

---

### Which Setting Wins? (Priority Order)

When the same setting exists at multiple levels, the more specific one always wins. For example, if a feature is allowed in your personal settings but blocked in project settings, the project rule will be applied.

| **Priority**    | **Scope / Source**    | **Description**                                    |
| --------------- | --------------------- | -------------------------------------------------- |
| **1 (Highest)** | **Managed**           | Highest priority — can't be overridden by anything |
| **2**           | **Command Line Args** | Temporary overrides for the current session only   |
| **3**           | **Local**             | Your personal rules for this specific repo         |
| **4**           | **Project**           | Team-shared rules committed in the repo            |
| **5 (Lowest)**  | **User**              | Lowest priority — your global defaults             |



## 7. Granular Security: Allow, Ask, and Deny Rules

`CLAUDE.md` is a *polite request* that the AI can occasionally overlook. **Permission Rules** in `settings.json` are **hard security guardrails** enforced by the system—even if you are running in YOLO mode!

### Evaluation Order: `Deny` $\rightarrow$ `Ask` $\rightarrow$ `Allow`
Whenever Claude attempts to use a tool (`Bash`, `Edit`, `Read`, `WebFetch`, etc.), rules are evaluated in strict order:
1. **`deny` (Always wins):** Completely blocks the action.
2. **`ask`:** Pauses execution and forces human approval—even in Auto or YOLO mode.
3. **`allow`:** Automatically approves the action without prompting.

### Production-Ready `settings.json` Example
You can manage these rules visually using the `/permissions` slash command or define them directly in `.claude/settings.json`:

```json
{
  "permissions": {
    "allow": [
      "Bash(git status)",
      "Bash(git add *)",
      "Bash(npm run test*)",
      "WebFetch(domain:github.com)"
    ],
    "ask": [
      "Bash(git push*)",
      "Bash(docker push*)",
      "Edit(package.json)"
    ],
    "deny": [
      "Read(.env*)",
      "Read(**/secrets/**)",
      "Bash(rm -rf *)",
      "Bash(sudo *)",
      "Bash(chmod *)"
    ]
  }
}
```

### Key Takeaways from This Setup
* **Safe operations** (`git status`, `npm run test`) run smoothly without interrupting your flow.
* **High-impact operations** (`git push`, editing `package.json`) require your explicit sign-off.
* **Destructive or sensitive operations** (`rm -rf`, `sudo`, reading `.env` files) are **100% blocked** at all times.

### Expanding Workspace Access
By default, Claude Code can only read and modify files inside the folder where you launched it. If you are working across a separate frontend and backend folder simultaneously, grant access to extra directories using:
* **CLI Flag:** `claude --add-dir ../backend-api`
* **Slash Command:** `/add-dir ../backend-api`

it is one persistent file per project (per developer's machine), not one file per session.

**settings.local.json**
**Automatically when you save a persistent permission prompt:** When Claude asks for approval to run a tool (like `WebFetch` or `Bash`) and you select **"Yes, and don't ask again for [domain/command]"**, Claude Code automatically creates the `.claude` folder and writes that rule into `.claude/settings.local.json` by default.

Once `.claude/settings.local.json` is created in your project's root directory, Claude Code reuses and updates that exact same file across **all future sessions** you run inside that project:

- **Shared across your sessions:** If you allow a rule (or save a setting) in Session 1, it is written to `.claude/settings.local.json` and automatically applies to Session 2, Session 3, and beyond inside that project.
    
- **Appends rather than replaces:** When you approve another rule later (for example, allowing a second website or blocking a Bash command), Claude appends the new rule into the existing `.claude/settings.local.json` rather than creating a new file.
    
- **Scoped to your machine only:** Because it is ignored by Git (`settings.local.json`), each developer on a team has their own local copy of that single file for that repository, separate from the team-wide `.claude/settings.json`.