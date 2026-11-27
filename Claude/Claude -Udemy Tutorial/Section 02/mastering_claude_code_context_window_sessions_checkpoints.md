# Mastering Claude Code: Context Window, Sessions, Parallel Workflows & Checkpoints

---

## 1. The Invisible Fuel Tank: Understanding the Context Window

Every AI coding assistant relies on a Large Language Model (LLM) as its brain, and every LLM operates inside a fixed working memory called the **Context Window**.

### The RAM Analogy
Think of the context window like your computer's **RAM**:
* When you open Chrome (50 tabs), VS Code, and Docker, each app eats a chunk of your 16 GB RAM. Once memory fills up, your system slows down and apps crash.
* Similarly, **everything** in a Claude Code session must fit inside its context window—your prompts, Claude's responses, files read, command outputs, `CLAUDE.md` rules, and built-in tool definitions.

```mermaid
pie title Inside Claude's 1,000,000-Token Context Window
    "System Prompt & Built-in Tools (~3% baseline)" : 3
    "CLAUDE.md & Skills" : 2
    "Conversation History & File Reads (Grows over time)" : 35
    "Compact Buffer (Reserved for summarization)" : 10
    "Free Working Space" : 50
```
![[Pasted image 20261127131838.png]]
### Tokens & Pricing Models
LLMs do not read words; they break text into **tokens** (1 token $\approx$ 4 characters, or $\approx \frac{3}{4}$ of an English word; 100 tokens $\approx$ 75 words). Both your input prompts and Claude's generated outputs consume tokens.

| Model | Context Window | Max Output | Best Use Case & Cost Profile |
| :--- | :--- | :--- | :--- |
| **Haiku** | 1M tokens | 128K tokens | **Cheapest & fastest.** Ideal for simple, straightforward tasks. |
| **Sonnet** | 1M tokens | 128K tokens | **Balanced.** Best for everyday medium-to-high complexity tasks. |
| **Opus** | 1M tokens | 128K tokens | **Deep intelligence.** Great for complex architecture and reasoning. |
| **Fable** | 1M tokens | 128K tokens | **Most advanced & expensive** (e.g., $8/1M input, $40/1M output). Reserve for your toughest challenges—don't hire a rocket scientist to change a light bulb. |

> **Inspect Your Fuel Tank Anytime:** Run **`/context`** inside a session to see a visual breakdown of how many tokens are consumed by system tools, skills, `CLAUDE.md`, and conversation messages.

---

## 2. Managing Memory Limits: Compaction vs. `/clear`

As you work in a long session, conversation history and tool outputs pile up—a phenomenon called **context bloating**. Even before typing your first prompt, Claude Code uses roughly **3% (~31K tokens)** of its 1M context window just for its system prompt, built-in tools, and skills.

### What Happens When the Window Fills Up? (Compaction)
When the context window approaches capacity, Claude automatically frees space through **Compaction**:
1. It first discards old tool call outputs.
2. It summarizes earlier parts of the conversation into a condensed summary.

```mermaid
flowchart LR
    A[Full Context Window] --> B[Auto-Compact / /compact]
    B --> C[Condensed Summary]
    C --> D{Repeated Compaction?}
    D -->|Yes 2x-3x+| E[Quality Loss & Forgotten Details]
    D -->|No| F[Continue Working]
    
    style E fill:#ffcccc,stroke:#cc0000
```

> **The Compression Catch:** Repeated compaction acts like compressing a 4K video over and over—each round loses fidelity. Important early details get summarized away, causing Claude to forget patterns or behave inconsistently.
> * **Rule of Thumb:** Follow **"One session, one task."** Never run marathon sessions across multiple days.
> * **Sticky Note vs. Tattoo:** Chat history is a sticky note (it falls off during compaction). **`CLAUDE.md` is a tattoo**—it stays loaded across compaction and across sessions. You can also add a `## Compact Instructions` section inside `CLAUDE.md` to tell Claude what it must always preserve when compacting.

### Compaction, `/clear`, and Exiting Compared

| Action / Command | What It Does | Keeps Permissions & MCP Connections? | Best Analogy |
| :--- | :--- | :--- | :--- |
| **`/compact [instructions]`** | Manually triggers summarization of the current chat while prioritizing your optional instructions. | Yes | Condensing 20 pages of meeting notes into 1 summary page. |
| **`/clear`** | Wipes the conversation history and gives you a brand-new context window inside the **same** session. | **Yes** | Staying in the **same conference room** and wiping the whiteboard clean. |
| **`/exit` + `claude`** | Closes the session completely and starts a brand-new session from scratch. | **No** | Moving to a **brand-new conference room** with a clean whiteboard. |

---

When you run `/compact`, Claude Code **compresses your active conversation history into a shorter summary** inside the current session's context window—and **yes, it is saved locally on your computer** inside that session's transcript file.

### What Happens Step-by-Step When You Run `/compact`

1. **Clears old tool outputs:** Claude first discards verbose intermediate results from earlier file reads and command executions.
    
2. **Summarizes the conversation:** Claude generates a condensed summary of what happened in the session so far (prioritizing key code snippets, your original request, and any custom instructions you passed via `/compact <instructions>` or a `## Compact Instructions` section in `CLAUDE.md`).
    
3. **Replaces active context:** In the active session's memory (RAM/context window), the sprawling chat history is replaced by that single summary, freeing up token space so you can keep working.
    
4. **Inspecting the summary:** Right after compaction finishes, you can press **`Ctrl + O`** inside the terminal to read the full generated summary.
    

### Where Is It Saved on Your Local Computer?

- **No separate file is created:** `/compact` does **not** create a standalone summary file in your project folder or `memory/` folder.
    
- **Stored in your local session transcript:** Every session's full log—including the compaction summary event—is stored locally on your machine inside your user home directory at: `~/.claude/projects/<project-folder>/<session-id>.jsonl`
    
- **Lifespan:** Because it lives inside that session's `.jsonl` file, it stays on your computer for **30 days of inactivity** by default (or whatever you set for `cleanupPeriodDays` in `settings.json`), allowing you to resume that compacted session anytime via `claude -r <session-id>`.
## Auto-Compact in Claude Code

**Auto-compact** is Claude Code's built-in memory management mechanism that automatically compresses your conversation history when the context window nears capacity, preventing your session from crashing due to token limits.

### Controlling & Customizing Auto-Compact

|**Goal**|**Command / Configuration**|**Notes**|
|---|---|---|
|**Enable / Disable via UI**|`/config` $\rightarrow$ Toggle **Auto-compact**|Saves `"autoCompactEnabled": true/false` in `~/.claude/settings.json`.|
|**Set a custom token threshold**|`/autocompact 400k` _(or `auto` for default)_|Compacts earlier (e.g., at 400K tokens) to save API costs and keep responses sharp.|
|**Override for one launch**|`claude --autocompact 400k`|Applies a custom threshold for the current run without changing saved settings.|
|**Set via `settings.json`**|`"autoCompactWindow": 400000`|Applies your preferred token ceiling across all models.|
|**Set via Environment Variable**|`CLAUDE_CODE_AUTO_COMPACT_WINDOW=400000` or `CLAUDE_AUTOCOMPACT_PCT_OVERRIDE=50`|Overrides CLI flags and settings files (ideal for scripts/CI).|
|**Compact manually on demand**|`/compact focus on <topic>`|Triggers compaction immediately while telling Claude what details to prioritize.|


## 3. Session Management & Auto-Memory

Every time you run `claude`, it opens an independent session stored locally in `~/.claude/projects/<project-folder>/<session-id>.jsonl` (automatically deleted after **30 days** of inactivity unless configured otherwise via `cleanupPeriodDays`).

### How Claude Remembers Across Sessions
Because new sessions start with zero memory of past chats, use one of two mechanisms to persist knowledge:
1. **`CLAUDE.md`:** Explicit project rules, architecture, and conventions loaded into every session.
2. **Auto-Memory:** Claude can save key learnings into `~/.claude/projects/<project-folder>/memory/` (such as `MEMORY.md`). While Claude *may* save details automatically, you can force it anytime by saying: *"Remember this: [fact or preference]."*

Auto-memory is also stored strictly locally on each computer—it does not sync automatically via your Anthropic account.

### Essential Session Commands

| Command | Mode | Purpose |
| :--- | :--- | :--- |
| **`claude -n <name>`** | CLI | Starts a new session with a memorable custom name (e.g., `claude -n security-fix`). |
| **`/rename <name>`** | Slash | Renames your current active session (e.g., `/rename bug-123`) so you don't have to track random Session IDs. |
| **`claude -c`** *(or `--continue`)* | CLI | Instantly resumes your most recently closed session in the current project. |
| **`claude -r <name-or-id>`** *(or `--resume`)* | CLI | Resumes a specific past session by name or ID. |
| **`/resume`** | Slash | Opens an interactive picker menu listing all saved sessions for the project. |

---

**standard local Claude Code CLI sessions are not automatically synced across two computers.** Each machine stores its own session transcripts locally under `~/.claude/projects/<encoded-path>/<session-id>.jsonl`, so running `claude --resume` on Computer B will not see sessions started on Computer A.



# 🌿 Claude Code: Branch, Subtask, Fork & Background

> [!abstract] TL;DR Four slash commands that let you **explore alternatives**, **delegate side jobs**, and **run work in parallel**, all without polluting your main [[Context Window]].

---

## 1. The Big Idea

Long sessions get cluttered. Every experiment, calculation, or test output eats into your [[Context Window]]. These four commands solve different versions of the same problem:

| Problem                                                       | Command       |
| ------------------------------------------------------------- | ------------- |
| "I want to try a different approach without losing this one." | `/branch`     |
| "I need a side answer, not all the noise."                    | `/subtask`    |
| "I want a parallel copy working while I keep going."          | `/fork`       |
| "This job is long. Free my terminal."                         | `/background` |
|                                                               |               |
## 2. Cheat Sheet

|Command|One-liner|What happens|Context impact|
|---|---|---|---|
|`/branch [name]`|_"Explore two paths."_|Clones the conversation up to now and **switches you into the new session**|New session has the history; original stays untouched|
|`/subtask <prompt>`|_"Delegate the task."_|Temporary background helper **inherits your history**, does a side job, **returns only the final answer**|Intermediate noise stays out of main context|
|`/fork [prompt]`|_"Run a copy alongside you."_|Clones the full session into an **independent background session**; you **stay** in your main one|Two sessions run in parallel|
## 3. Command Deep Dive

### 🌳 `/branch [name]`: Explore two paths

- Clones your conversation **up to the current point**.
- **Switches you into the new session immediately.**
- Your original session is preserved as **Approach A**; the branch becomes **Approach B**.
- Best for: testing a risky refactor, comparing two designs, "what if I tried X instead?"
claude -c --fork-session





```mermaid
graph LR
    A[Main session] --> B{/branch}
    B --> C[Original: Approach A]
    B --> D[New branch: Approach B]
    D -.->|you are switched here| E((You))
```

### 🧩 `/subtask <prompt>`: Delegate the task

- Spawns a **temporary background helper**.
- The helper **inherits your history**, so it knows what you are working on.
- It runs the side job (e.g., a calculation, or listing the tests to write).
- **Only the final answer returns** to your main session.
- Why it matters: your main context stays **lean and focused**.

```mermaid
sequenceDiagram
    participant You as Main session
    participant H as Subtask helper
    You->>H: /subtask <prompt> (history inherited)
    Note over H: Works through steps,<br/>noise stays here
    H-->>You: Final answer only
``` 

### 🔀 `/fork [prompt]`: Run a copy alongside you

- Clones the **full session** into an **independent background session**.
- You **keep working** in your main session.
- The optional `[prompt]` gives the fork its own instruction.
- Best for: running an alternative in parallel, or kicking off a side investigation while you continue.

```text
/fork investigate why the login test is flaky
```

```mermaid
graph TD
    M[Main session] -->|/fork| F[Background fork]
    M --> M2[You keep working here]
    F --> F2[Fork works independently]
```
✅ **Branch** switches you into a copy; **Fork** leaves you where you are.
---

`/branch` and `/fork` both clone your full session, but they differ in where you end up and what the copy does.

|Aspect|`/branch [name]`|`/fork [prompt]`|
|---|---|---|
|**Mental model**|"Explore two paths"|"Run a copy alongside you"|
|**Where you end up**|Switched into the **new** session immediately|You **stay** in your main session|
|**Where the copy runs**|In the foreground, as your active session|In the **background**, independent|
|**Original session**|Left untouched, waiting for you to return|Remains your active session|
|**Optional argument**|`[name]` labels the branch|`[prompt]` gives the fork its own task|
|**Working style**|Sequential: try B, then compare with A|Parallel: both progress at once|
|**Best for**|Testing a different approach (Approach B) without ruining Approach A|Side investigations while you keep working|
|**Closed-session CLI equivalent**|`claude -c --fork-session`|None mentioned in the tutorial|
**Rule of thumb:** if _you_ want to work in the copy, use `/branch`. If you want the copy to work _without you_, use `/fork`.
![[Pasted image 20261127150718.png]]
## 5. Checkpoints: `Ctrl + Z` on Steroids

When Claude refactors multiple files and heads in the wrong direction, manual `Ctrl + Z` becomes guesswork and `git commit` after every tiny prompt clutters your repository history. **Checkpoints** solve this automatically.

### How Checkpoints Work
Before executing **every prompt**, Claude Code silently captures a snapshot of your project files. If something breaks, you can rewind instantly:
1. Press **`Esc` twice** (`Esc` + `Esc`) or run **`/rewind`**.
2. Select the prompt point you want to roll back to (Claude displays a summary of files and lines modified).
3. Choose your restore mode:
   * **Restore code and conversation** (reverts both file edits and chat history)
   * **Restore code only** (reverts files while keeping chat context)
   * **Restore conversation only** (rewinds chat without touching files)

### Critical Limitations & Best Practices

| Limitation | Why It Happens | How to Prevent / Handle It |
| :--- | :--- | :--- |
| **Bash/Python file edits aren't tracked** | Checkpoints only track files modified via Claude's built-in `Edit` and `Write` tools—not shell commands like `rm file.txt` or Python scripts. | Add this rule to your **`CLAUDE.md`**:<br>*"Always modify files with the Edit or Write tools, never via Bash or Python scripts, so rewind checkpoints capture them."* |
| **Manual outside edits aren't tracked** | Changes you make yourself in your editor during a session aren't recorded by Claude's snapshots. | Avoid manually editing the same files mid-prompt while Claude is running. |
| **Tied to session lifespan (30 days)** | Checkpoints live inside your local session data and cannot be shared with teammates. | **Checkpoints = Local Undo; Git = Permanent History.** Always create a feature branch and `git commit` before handing Claude a massive task. |