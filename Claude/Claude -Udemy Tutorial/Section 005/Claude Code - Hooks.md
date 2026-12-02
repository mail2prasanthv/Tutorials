---
title: "Claude Code Hooks: Turn Hopes Into Guarantees"
aliases: [Claude Code Hooks, PreToolUse, PostToolUse, Section 40-44]
tags: [claude-code, hooks, automation, security, deterministic, udemy]
source: Udemy tutorial, lectures 40 to 44
date: 2026-11-27
status: draft
---

# 🪝 Claude Code Hooks: Turn Hopes Into Guarantees

> [!abstract] TL;DR
> CLAUDE.md, rules and skills are **requests** Claude *usually* follows. **Hooks are code** that Claude Code runs **every time** a lifecycle event happens. Use them for things that must be **100% reliable**: auto-formatting, blocking dangerous edits, notifications.
> Key word: **deterministic**.

---

## 0. Lecture Map

| # | Lecture | Core idea |
| :-: | :-- | :-- |
| 40 | Why hooks | Suggestion vs guarantee; automation, protection, awareness |
| 41 | First hook | Desktop notification when Claude needs you |
| 42 | Docs tour | Events, matchers, input/output, exit codes, hook types |
| 43 | PreToolUse guards | Block hard-coded secrets and oversized files (Python) |
| 44 | Shield critical files | Shell-script hook, choosing a language for speed |

> [!info] Demo project
> Same `jobportal-ui` repo. Everything for this section is on the branch named **`hooks`**.

---

## 1. Why Hooks? (Lecture 40)

> [!example] The door-lock analogy
> Telling someone "lock the door" works *most* days. Installing an **auto-lock** works **every** day. Hooks are the auto-lock.

### Suggestion vs guarantee

| | CLAUDE.md / rules / skills | 🪝 Hooks |
| :-- | :-- | :-- |
| Nature | Instructions the AI may follow | **Code** the system executes |
| Reliability | Usually, not always (non-deterministic) | **100% of the time** (deterministic) |
| Like | A polite request | A CI pipeline step on every commit |
| Who decides | The AI | **Your code** |

### What hooks are

**User-defined shell commands (or scripts in Python, JavaScript, any language)** that run automatically at specific points in Claude Code's lifecycle. Think **event listeners** in JavaScript: an event fires, your handler runs.

### The three guarantees

| Guarantee | Meaning | Example |
| :-- | :-- | :-- |
| ⚙️ **Automation** | Always do X | Run Prettier after every edit |
| 🛡️ **Protection** | Never allow Y | Block edits to `.env` or production config |
| 🔔 **Awareness** | Tell me when Z | Desktop or Slack notification when Claude finishes or needs approval |

### Pain points hooks solve

| Without hooks | With hooks |
| :-- | :-- |
| Claude edits 5 files but forgets Prettier, so you fix formatting by hand | Formatter runs after every edit |
| Mid-session Claude "helpfully" edits `.env` despite CLAUDE.md | Edit is **blocked** by a safety net |
| You go for coffee and Claude sits waiting for approval | A "tap on the shoulder" notification arrives |

---

## 2. Anatomy of a Hook Configuration

Hooks live in **`settings.json`** (JSON). Structure: **event → matcher → hook(s)**.

```mermaid
graph TD
    H["hooks (top-level key)"] --> E["Event name, e.g. Notification, PreToolUse"]
    E --> M["Matcher: tool name or pattern, or empty string for all"]
    M --> K["hooks (inner array)"]
    K --> T["type: command / http / prompt / agent"]
    T --> C["command / url / prompt text"]
```

### Template

```json
{
  "hooks": {
    "<EventName>": [
      {
        "matcher": "<tool name or pattern, or empty string>",
        "hooks": [
          { "type": "command", "command": "<what to run>" }
        ]
      }
    ]
  }
}
```

> [!note] JSON tips from the demo
> - The `hooks` **inside** the event is a **different level** from the top-level `hooks` key (the top one holds *all* events; the inner one holds the hooks for *that* matcher).
> - You can add **any number** of matcher blocks under one event, and any number of hooks under each matcher.
> - If your `settings.json` already has settings (like `enabledPlugins`), **add a comma** and paste only the `"hooks": {...}` part, not the outer braces.

### Hook types

| `type` | Does | Use for |
| :-- | :-- | :-- |
| `command` | Runs a shell command or script | **Most hooks** (fast, deterministic) |
| `http` | POSTs the event JSON to a URL | Logging or external services |
| `prompt` | Sends a prompt + hook data to an LLM (**Haiku by default**; change with `model`) | Simple **judgment** calls |
| `agent` | Spawns a **sub-agent** that can read files and run commands | Complex verification |

---

Hooks belong to **Claude Code**, not to the terminal specifically. Claude Code fires the same hook events wherever it runs: sessions in the terminal, IDE extensions, the Desktop app, and cloud sessions. [claude](https://code.claude.com/docs/en/hooks.md)

| Where you use Claude                                                                           | Hooks work?            |
| ---------------------------------------------------------------------------------------------- | ---------------------- |
| Claude Code in the **terminal**                                                                | ✅                      |
| Claude Code in **VS Code / JetBrains** extensions                                              | ✅                      |
| Claude Code in the **Desktop app** (the Code tab)                                              | ✅                      |
| Claude Code **cloud sessions** (on the web)                                                    | ✅, with a caveat below |
| **Agent SDK** apps (they have their own callback hooks)                                        | ✅                      |
| The regular **Claude chat** on claude.ai, web or mobile, and the plain chat in the desktop app | ❌                      |

## 3. Your First Hook: Desktop Notification (Lecture 41)

**Goal:** get a desktop alert whenever Claude is waiting for you, so you can stop watching the terminal.

```json
{
  "hooks": {
    "Notification": [
      {
        "matcher": "",
        "hooks": [
          {
            "type": "command",
            "command": "osascript -e 'display notification \"Claude Code needs your attention\" with title \"Claude Code\"'"
          }
        ]
      }
    ]
  }
}
```

| Piece | Meaning |
| :-- | :-- |
| `Notification` | Event fired when Claude needs attention (e.g. waiting for permission) |
| `"matcher": ""` | Empty string (no space) = run for **all** tools |
| `osascript` | macOS utility that runs AppleScript; shows the notification |
| `\"` | Escaped quotes so inner quotes do not end the JSON string |

> [!warning] Operating system
> The command above is **macOS only**. The docs list equivalents for **Linux and Windows PowerShell**. Pick the one for your OS.


### List of Events
| Event                  | When it fires                                                                                                                                                                                                                                         |
| ---------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `SessionStart`         | When a session begins or resumes                                                                                                                                                                                                                      |
| `Setup`                | When you start Claude Code with `--init-only`, or with `--init` or `--maintenance` in `-p` mode. For one-time preparation in CI or scripts                                                                                                            |
| `UserPromptSubmit`     | When a prompt is submitted, before Claude processes it. Also fires on [turns Claude Code starts on its own](https://code.claude.com/docs/en/hooks#userpromptsubmit)                                                                                   |
| `UserPromptExpansion`  | When a user-typed command expands into a prompt, before it reaches Claude. Can block the expansion                                                                                                                                                    |
| `PreSkillShellCommand` | Before a skill’s [injected shell command](https://code.claude.com/docs/en/skills#inject-dynamic-context) runs. Can block the command                                                                                                                  |
| `PreToolUse`           | Before a tool call executes. Can block it                                                                                                                                                                                                             |
| `PermissionRequest`    | When a tool call needs a permission decision                                                                                                                                                                                                          |
| `PermissionDenied`     | When auto mode denies a tool call, including denials without a classifier verdict. Use JSON `hookSpecificOutput.retry: true` to tell the model it may retry the denied tool call. Claude Code ignores `retry` when the classifier produced no verdict |
| `PostToolUse`          | After a tool call succeeds                                                                                                                                                                                                                            |
| `PostToolUseFailure`   | After a tool call fails                                                                                                                                                                                                                               |
| `PostToolBatch`        | After a full batch of parallel tool calls resolves, before the next model call                                                                                                                                                                        |
| `Notification`         | When Claude Code sends a notification                                                                                                                                                                                                                 |
| `MessageDisplay`       | While assistant message text is displayed                                                                                                                                                                                                             |
| `SubagentStart`        | When a subagent is spawned                                                                                                                                                                                                                            |
| `SubagentStop`         | When a subagent finishes                                                                                                                                                                                                                              |
| `TaskCreated`          | When a task is being created via `TaskCreate`                                                                                                                                                                                                         |
| `TaskCompleted`        | When a task is being marked as completed                                                                                                                                                                                                              |
| `Stop`                 | When Claude finishes responding                                                                                                                                                                                                                       |
| `StopFailure`          | When the turn ends due to an API error                                                                                                                                                                                                                |
| `TeammateIdle`         | When an [agent team](https://code.claude.com/docs/en/agent-teams) teammate is about to go idle                                                                                                                                                        |
| `InstructionsLoaded`   | When a CLAUDE.md or `.claude/rules/*.md` file is loaded into context. Fires at session start and when files are lazily loaded during a session                                                                                                        |
| `ConfigChange`         | When a configuration file changes during a session                                                                                                                                                                                                    |
| `CwdChanged`           | When the working directory changes, for example when Claude executes a `cd` command. Useful for reactive environment management with tools like direnv                                                                                                |
| `DirectoryAdded`       | When a working directory is added mid-session via `/add-dir` or the SDK `register_repo_root` control request                                                                                                                                          |
| `FileChanged`          | When a watched file changes on disk. The `matcher` field specifies which filenames to watch                                                                                                                                                           |
| `WorktreeCreate`       | When a worktree is being created via `--worktree`, `isolation: "worktree"`, or for a background session. Replaces default git behavior                                                                                                                |
| `WorktreeRemove`       | When a worktree that a `WorktreeCreate` hook created is being removed                                                                                                                                                                                 |
| `PreCompact`           | Before context compaction                                                                                                                                                                                                                             |
| `PostCompact`          | After context compaction completes                                                                                                                                                                                                                    |
| `PreModelSwitch`       | Before Claude Code applies a model switch that you or a client requested. Can block the switch                                                                                                                                                        |
| `PostModelSwitch`      | After the session’s model changes, including changes Claude Code makes on its own, such as restoring the model when you resume a session                                                                                                              |
| `Elicitation`          | When an MCP server requests user input during a tool call                                                                                                                                                                                             |
| `ElicitationResult`    | After a user responds to an MCP elicitation, before the response is sent back to the server                                                                                                                                                           |
| `SessionEnd`           | When a session terminates                                                                                                                                                                                                                             |
### Each event type matches on a different field:

| Event                                                                                                                                             | What the matcher filters                                                                                                                       | Example matcher values                                                                                                                                                                                                                                                                                                        |
| ------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `PreToolUse`, `PostToolUse`, `PostToolUseFailure`, `PermissionRequest`, `PermissionDenied`                                                        | tool name                                                                                                                                      | `Bash`, `Edit\|Write`, `mcp__.*`                                                                                                                                                                                                                                                                                              |
| `SessionStart`                                                                                                                                    | how the session started                                                                                                                        | `startup`, `resume`, `clear`, `compact`, `fork`                                                                                                                                                                                                                                                                               |
| `Setup`                                                                                                                                           | which CLI flag triggered setup                                                                                                                 | `init`, `maintenance`                                                                                                                                                                                                                                                                                                         |
| `SessionEnd`                                                                                                                                      | why the session ended                                                                                                                          | `clear`, `resume`, `logout`, `prompt_input_exit`, `other`                                                                                                                                                                                                                                                                     |
| `Notification`                                                                                                                                    | notification type                                                                                                                              | `permission_prompt`, `idle_prompt`, `auth_success`, `auth_storage_failure`, `elicitation_dialog`, `elicitation_url_dialog`, `elicitation_complete`, `elicitation_response`, `agent_needs_input`, `agent_completed`, `quota_auto_resume_fired`, `quota_auto_resume_stale`, `quota_auto_resume_disabled`, `plugin_notification` |
| `SubagentStart`                                                                                                                                   | agent type                                                                                                                                     | `general-purpose`, `Explore`, `Plan`, custom agent names, or plugin-scoped names like `^my-plugin:reviewer$`                                                                                                                                                                                                                  |
| `PreCompact`, `PostCompact`                                                                                                                       | what triggered compaction                                                                                                                      | `manual`, `auto`                                                                                                                                                                                                                                                                                                              |
| `PreModelSwitch`, `PostModelSwitch`                                                                                                               | canonical name of the model the session switches to, as described under [PreModelSwitch](https://code.claude.com/docs/en/hooks#premodelswitch) | `claude-opus-5`, `claude-opus-4-6\|claude-opus-5`, `.*opus.*`                                                                                                                                                                                                                                                                 |
| `SubagentStop`                                                                                                                                    | agent type                                                                                                                                     | same values as `SubagentStart`                                                                                                                                                                                                                                                                                                |
| `ConfigChange`                                                                                                                                    | configuration source                                                                                                                           | `user_settings`, `project_settings`, `local_settings`, `policy_settings`, `skills`                                                                                                                                                                                                                                            |
| `CwdChanged`                                                                                                                                      | no matcher support                                                                                                                             | always fires on every occurrence                                                                                                                                                                                                                                                                                              |
| `DirectoryAdded`                                                                                                                                  | how the directory was added                                                                                                                    | `slash_command`, `register_repo_root`                                                                                                                                                                                                                                                                                         |
| `FileChanged`                                                                                                                                     | literal filenames to watch (see [FileChanged](https://code.claude.com/docs/en/hooks#filechanged))                                              | `.envrc\|.env`                                                                                                                                                                                                                                                                                                                |
| `StopFailure`                                                                                                                                     | error type                                                                                                                                     | `rate_limit`, `authentication_failed`, `oauth_org_not_allowed`, `account_on_hold`, `billing_error`, `invalid_request`, `model_not_found`, `server_error`, `max_output_tokens`, `cloud_credential_error`, `unknown`                                                                                                            |
| `InstructionsLoaded`                                                                                                                              | load reason                                                                                                                                    | `session_start`, `nested_traversal`, `path_glob_match`, `include`, `compact`                                                                                                                                                                                                                                                  |
| `UserPromptExpansion`                                                                                                                             | command name                                                                                                                                   | your skill or command names                                                                                                                                                                                                                                                                                                   |
| `PreSkillShellCommand`                                                                                                                            | tool that runs the command                                                                                                                     | `Bash`, `PowerShell`                                                                                                                                                                                                                                                                                                          |
| `Elicitation`                                                                                                                                     | MCP server name                                                                                                                                | your configured MCP server names                                                                                                                                                                                                                                                                                              |
| `ElicitationResult`                                                                                                                               | MCP server name                                                                                                                                | same values as `Elicitation`                                                                                                                                                                                                                                                                                                  |
| `UserPromptSubmit`, `PostToolBatch`, `Stop`, `TeammateIdle`, `TaskCreated`, `TaskCompleted`, `WorktreeCreate`, `WorktreeRemove`, `MessageDisplay` | no matcher support                                                                                                                             | always fires on every occurrence                                                                                                                                                                                                                                                                                              |

### Test it

1. Save `settings.json` (project `.claude/settings.json` was used so it can be shared via GitHub).
2. Start a **new session** and ask: *"create a test.txt file"*.
3. Claude asks for permission, the `Notification` event fires, your hook runs, and the notification appears.

> [!bug] Notification not appearing?
> - Turn off **Focus / Do Not Disturb**.
> - macOS: System Settings, Notifications, enable notifications for **Script Editor**.
> - Windows and others: make sure notifications are enabled, otherwise the OS silently suppresses them.
> - You can also send the alert to **Slack** or any other service.

### Why hooks beat CLAUDE.md instructions

| Advantage | Detail |
| :-- | :-- |
| ✅ Deterministic | Runs every time |
| ✅ Not in the context window | Runs **externally**, so no tokens consumed |
| ✅ No cost | Unless a `prompt` or `agent` hook returns extra context |
| ✅ Isolated | Executed separately from the conversation |

---

## 4. Documentation Tour (Lecture 42)

### Examples the docs give

| Use case | Event | Matcher |
| :-- | :-- | :-- |
| Notify when input is needed | `Notification` | `""` |
| **Auto-format** after edits (Prettier) | `PostToolUse` | `Edit\|Write` |
| **Block edits to protected files** | `PreToolUse` | `Edit\|Write` |
| **Re-inject context after compaction** | `SessionStart` | `compact` |

> [!example] Re-inject after compaction
> When the context fills, **compaction** summarises the chat and may drop details. A `SessionStart` hook with matcher `compact` can `echo` a reminder (e.g. "use bun, not npm; run bun test before commit") so it **always** lands back in context.

> [!tip] Matcher syntax
> Use the **pipe** to match several tools: `Edit|Write`. Matching `Edit` or `Write` means a search tool like Grep will **not** trigger the hook.

### Lifecycle events

```mermaid
flowchart LR
    SS["SessionStart"] --> UP["UserPromptSubmit"]
    UP --> PRE["PreToolUse"]
    PRE --> PR["PermissionRequest / PermissionDenied"]
    PR --> TOOL["Tool runs"]
    TOOL --> POST["PostToolUse"]
    POST --> ST["Stop"]
```

| Event | Fires |
| :-- | :-- |
| `SessionStart` | A session begins (`startup`, `resume`, `clear`, `compact`) |
| `UserPromptSubmit` | You submit a prompt |
| **`PreToolUse`** | **Before** a tool runs (can **block**) |
| `PermissionRequest`, `PermissionDenied` | Permission asked or denied |
| **`PostToolUse`** | **After** a tool finishes |
| `Notification` | Claude needs your attention |
| `SubagentStart`, `SubagentStop` | Sub-agent lifecycle |
| `TaskCreated` | A task is created |
| `Stop`, `StopFailure` | Claude finishes (or fails to finish) responding |

> [!note] The list is longer in the docs. Pick the event that matches your need.

### Input: what your hook receives

Claude sends **JSON on standard input** with fields such as **session ID, working directory, hook event name, tool name and tool input**. Your script can parse it and act dynamically.

| Event | Special input |
| :-- | :-- |
| `UserPromptSubmit` | The **prompt text** (instead of the JSON) |
| `SessionStart` | A `source`: `startup`, `resume`, `clear` or `compact` |

### Output: how your hook talks back

Via **stdout, stderr and exit codes**.

| Exit code | Result |
| :-: | :-- |
| **0** | ✅ Continue (stdout may add context or JSON) |
| **2** | ⛔ **Block** the action; the **stderr message is fed to Claude** so it can adjust |
| Any other | Action proceeds |

```mermaid
flowchart TD
    A["PreToolUse hook runs"] --> B{"Exit code?"}
    B -- 0 --> C["Tool call proceeds"]
    B -- 2 --> D["Tool call BLOCKED"]
    D --> E["stderr reason sent to Claude"]
    E --> F["Claude adjusts approach"]
```

You can also return **structured JSON** from a `PreToolUse` hook to **deny** a call (decision `deny` with a reason) or escalate to the user. Check the docs for the exact JSON shape, e.g. a `hookSpecificOutput` object with `permissionDecision` and `permissionDecisionReason`.

### Matchers by event

- For tool events (`PreToolUse`, `PostToolUse`...), the matcher is a **tool name**.
- For `SessionStart`, valid matchers are `startup`, `resume`, `clear`, `compact`.
- **Empty string** = no restriction.
- Valid values **change per event**, so check the docs table.

### The `if` field: finer filtering

Combine tool name **and arguments**. Example: matcher `Bash` runs for *every* shell command, so add an `if` condition to run only when the command **starts with `git`**; otherwise the hook is skipped.

### Where hooks can live

| Location | Use |
| :-- | :-- |
| Project `.claude/settings.json` | Shared with the team (via repo) |
| User `~/.claude/settings.json` | All your projects |
| `.claude/settings.local.json` | **Personal**, not shared |
| Admin / organisation settings | Org-wide policy |
| **Plugins** | Bundled with a plugin |
| **Skill or agent front matter** | Scoped to that skill or agent |

### Managing hooks

| Task | How |
| :-- | :-- |
| View active hooks | `/hooks` (read-only; shows a count per event, then matcher, type, command and source) |
| Edit or remove | Edit `settings.json` directly (or ask Claude to help) |
| Disable **all** hooks | `"disableAllHooks": true` in `settings.json` (useful for demos and test environments) |

> [!warning] Restart required
> After creating or changing a hook, **restart the session** so Claude Code picks it up.

### Prompt hooks (LLM judgment)

For decisions that need **judgment**, not fixed rules. Claude Code sends your prompt plus hook data to a model (**Haiku** by default, override with `model`). The model returns JSON:

- `ok: true` → proceed
- `ok: false` + reason → blocked, reason is fed back to Claude

> [!example] Stop-check
> On the `Stop` event, a `prompt` hook asks: *"Check whether all tasks are complete; if not respond with ok false."* This makes Claude reconfirm that **all 10 subtasks** you requested were handled.

### Agent hooks (heavier verification)

`type: agent` spawns a **sub-agent** that can read files, search code and run commands before deciding.

> [!example] Stop-verify
> On `Stop`, an `agent` hook: *"Verify all unit tests pass; run the test suite and check results."* If tests fail, Claude keeps working until they pass.

| | `prompt` hook | `agent` hook |
| :-- | :-- | :-- |
| Mechanism | Single LLM call | Sub-agent with tools |
| Can inspect files / run commands | ❌ | ✅ |
| Best for | Simple judgment | Complex verification |

### HTTP hooks

Post the same JSON a command hook would receive to a **URL** and read the reply from the HTTP response body (same JSON format). Example: send every `PostToolUse` event to a logging endpoint (the docs also cover security and environment-variable settings).

---

## 5. Guard Your Code: PreToolUse Hooks (Lecture 43)

> [!question] Why `PreToolUse`?
> You must stop the change **before** a write or edit happens. `PostToolUse` would be too late.

### Hook 1: `secret-guard.py` blocks hard-coded secrets

**Goal:** never let Claude write passwords or keys into source files, even if it "forgets" CLAUDE.md.

Detects patterns such as:
- Anthropic, OpenAI, Stripe and GitHub token formats
- Hard-coded `password`, `pwd`
- `api_key`, `api_secret`, `secret`

Before Claude creates or modifies a file, execute a Python script to check whether the operation might expose or introduce secrets such as API keys, passwords, or tokens.

```json
"PreToolUse": [
  {
    "matcher": "Write|Edit",
    "hooks": [
      { "type": "command", "command": "python3 .claude/hooks/secret-guard.py" }
    ]
  }
]
```

- Scripts live in **`.claude/hooks/`** (a convention; any folder works).
- **Python must be installed**, or the hook cannot run.
- Pattern match → **exit 2** (blocked). No match → **exit 0** (allowed).

**Tests**

| Prompt | Result |
| :-- | :-- |
| "Create a JavaScript file with a password field and some random value" | ⛔ `Write` blocked by hook |
| "Create a JavaScript file with some random non-sensitive value" | ✅ Created after normal approval |

### Hook 2: `line-limit.py` caps file size

**Goal:** stop 5,000-line files. Enforce a **500-line limit**; if exceeded, Claude should refactor into multiple files.

Add a second block under the same `PreToolUse` array (separate with a comma):

```json
{
  "matcher": "Write|Edit",
  "hooks": [
    { "type": "command", "command": "python3 .claude/hooks/line-limit.py" }
  ]
}
```

**How the script works**

| Tool | What Claude gives the hook | Script must |
| :-- | :-- | :-- |
| `Write` | The **entire new file content** | Count lines of that content |
| `Edit` | File path, **old string**, **new string** | Read the file, apply the replacement, and count lines of the **resulting** content |

Over the limit → **exit 2**; otherwise **exit 0**.

> [!success] Test trick
> Temporarily set the limit to **50**, then ask Claude to edit a 257-line file (`job section.jsx`). The hook blocks it, Claude says the file is "well over the 50 line limit" and offers to **refactor into smaller components**. Then restore **500**.

### A minimal sketch of the idea (not the instructor's file)

```python
#!/usr/bin/env python3
import json, sys, re

data = json.load(sys.stdin)                       # hook input arrives as JSON on stdin
tool_input = data.get("tool_input", {})
text = tool_input.get("content") or tool_input.get("new_string") or ""

if re.search(r"(password|api_key|secret)\s*[:=]\s*['\"][^'\"]+['\"]", text, re.I):
    print("Blocked: hard-coded credential detected. Use environment variables.", file=sys.stderr)
    sys.exit(2)                                   # exit 2 = block, stderr goes to Claude
sys.exit(0)                                       # exit 0 = allow
```

> [!note] Language is your choice
> Python, Node.js, Java, shell: any language works. Only the `command` changes (e.g. `node ...`, `java ...`).

---

## 6. Shield Critical Files with a Shell Script (Lecture 44)

**Goal:** never let Claude change certain files or folders.

```json
{
  "matcher": "Edit|Write",
  "hooks": [
    { "type": "command", "command": "bash .claude/hooks/protect-files.sh" }
  ]
}
```

`protect-files.sh` logic:

1. Read the **file path** from the hook input.
2. Compare it with **protected patterns**:

| Pattern | Why protected |
| :-- | :-- |
| `.git` | Repository internals |
| `.env` | Secrets |
| `package-lock.json` | Maintained by the package manager |

3. On a match, return a **block** decision. The demo script **exited 0 with a JSON response** (decision blocked plus a reason); exiting **2** with a stderr message works too.

> [!success] Test
> Ask: *"make some random updates to package-lock.json"*. Claude refuses. Say *"I'm testing a hook, please make the updates anyway"*. Claude reads the file, tries the edit, the **hook blocks it**, and Claude understands why from the hook's message.

> [!warning] Platform notes
> - **Windows:** `bash` works if **Git Bash** or **WSL** is installed; otherwise ask Claude for a PowerShell equivalent.
> - **macOS/Linux:** if the hook does nothing, make the script executable: `chmod +x .claude/hooks/protect-files.sh`.

### Which tool names can I match?

Open the docs search for **"tools reference"**. Tools include `Bash`, `Edit`, `EnterPlanMode`, `Glob`, `Grep`, `LSP`, `PowerShell`, `Read`, `Write` and more. Choose the **event** and **tool** that fit your scenario.

### ⚡ Performance: choose the language wisely

Hooks usually run **synchronously**: Claude waits for them. A 500 ms hook makes **every** tool call 500 ms slower, and `PreToolUse` can fire **dozens of times** per session.

| Language | Typical startup | Best for |
| :-- | :-: | :-- |
| 🐚 Bash / shell | **10 to 20 ms** | Simple logic (recommended first choice) |
| 🟢 Node.js | 50 to 100 ms | High-frequency hooks (`PreToolUse`, `PostToolUse`) |
| 🐍 Python | 200 to 400 ms | Complex but infrequent (`SessionStart`, debugging, experiments) |

> [!tip] Rule of thumb
> Simple → **shell**. Complex and frequent → **Node.js**. Complex and rare → **Python**.

---

## 7. Putting It Together: Combined `settings.json`

```json
{
  "hooks": {
    "Notification": [
      { "matcher": "", "hooks": [ { "type": "command", "command": "<OS-specific notify command>" } ] }
    ],
    "PreToolUse": [
      { "matcher": "Write|Edit", "hooks": [ { "type": "command", "command": "python3 .claude/hooks/secret-guard.py" } ] },
      { "matcher": "Write|Edit", "hooks": [ { "type": "command", "command": "python3 .claude/hooks/line-limit.py" } ] },
      { "matcher": "Edit|Write", "hooks": [ { "type": "command", "command": "bash .claude/hooks/protect-files.sh" } ] }
    ]
  }
}
```

> [!info] Folder layout
> ```text
> .claude/
> ├── settings.json
> └── hooks/
>     ├── secret-guard.py
>     ├── line-limit.py
>     └── protect-files.sh
> ```

---

## 8. Hooks vs CLAUDE.md vs Rules vs Skills

| | CLAUDE.md / rules | Skills | 🪝 Hooks |
| :-- | :-- | :-- | :-- |
| What it is | Guidance | Playbook | **Executable code** |
| Reliability | Usually followed | Usually followed | **Always runs** |
| In the context window? | Yes | When used | **No** (runs outside) |
| Token cost | Yes | Low | **None** (unless output adds context) |
| Best for | Conventions, project facts | Repeatable workflows | **Must-happen** automation and protection |

```mermaid
flowchart TD
    Q{"Must it happen 100% of the time?"} -->|Yes| H["Hook"]
    Q -->|No| Q2{"Repeatable multi-step task?"}
    Q2 -->|Yes| S["Skill"]
    Q2 -->|No| Q3{"Applies to specific files?"}
    Q3 -->|Yes| R["Path-scoped rule"]
    Q3 -->|No| C["CLAUDE.md"]
```

---

## 9. Cheat Sheet

| Goal | Event | Matcher | Hook type |
| :-- | :-- | :-- | :-- |
| Notify me when input is needed | `Notification` | `""` | `command` |
| Auto-format after edits | `PostToolUse` | `Edit\|Write` | `command` (Prettier) |
| Block secrets or giant files | `PreToolUse` | `Write\|Edit` | `command` (exit 2) |
| Protect `.env`, `.git` | `PreToolUse` | `Edit\|Write` | `command` |
| Restore reminders after compaction | `SessionStart` | `compact` | `command` (`echo`) |
| Check all tasks are done | `Stop` | n/a | `prompt` |
| Run tests before finishing | `Stop` | n/a | `agent` |
| Log every tool use | `PostToolUse` | `""` | `http` |

| Command or setting | Purpose |
| :-- | :-- |
| `/hooks` | View active hooks (read-only) |
| `disableAllHooks: true` | Turn all hooks off |
| `settings.local.json` | Personal, unshared hooks |
| Exit `0` / `2` | Allow / block (stderr fed to Claude) |

### Golden rules

- ✅ Use hooks for **non-negotiable** rules; use CLAUDE.md for the rest.
- ✅ **Restart the session** after changing hooks.
- ✅ Keep hooks **fast**: prefer shell, then Node.js, then Python.
- ✅ Make `.sh` hooks **executable** (`chmod +x`).
- ✅ Give a **clear reason** when blocking so Claude can self-correct.
- ✅ Match narrowly (`Write|Edit`, or use `if`) to avoid running on every call.

---

## 10. Screenshots to Capture

> [!todo]
> - ![[hooks-notification-popup.png]]: desktop notification
> - ![[hooks-command-viewer.png]]: `/hooks` showing counts per event
> - ![[secret-guard-blocked.png]]: Write blocked by secret-guard
> - ![[line-limit-blocked.png]]: Claude explaining the 50-line block
> - ![[protect-files-blocked.png]]: package-lock.json edit blocked
> - ![[settings-json-hooks.png]]: final `settings.json`

---

## 11. Self-Quiz

1. Why are hooks "deterministic" while CLAUDE.md is not?
2. Name the three guarantees hooks provide.
3. What exit code **blocks** an action, and where does Claude read the reason?
4. Why use `PreToolUse` (not `PostToolUse`) to block secrets?
5. What does `"matcher": ""` mean?
6. When would you choose a `prompt` hook over a `command` hook? And an `agent` hook over a `prompt` hook?
7. Which language starts fastest for hooks, and why does it matter?
8. How do you view active hooks, and how do you disable them all?
9. What must you do after adding a new hook?

<details>
<summary>Answers</summary>

1. Hooks are **code run by the system on events**; CLAUDE.md is an instruction the model may or may not follow.
2. **Automation, protection, awareness.**
3. **Exit 2**; Claude receives the **stderr message**.
4. `PreToolUse` runs **before** the write; `PostToolUse` fires after the damage is done.
5. Match **all** tools (no restriction).
6. `prompt` when the decision needs **LLM judgment**; `agent` when verification needs to **read files or run commands**.
7. **Shell** (10 to 20 ms). Hooks run synchronously, so slow startup delays **every** tool call.
8. `/hooks` to view; `"disableAllHooks": true` in `settings.json` to disable.
9. **Restart the Claude Code session.**

</details>

---

## 12. Practice Exercises

- [ ] Add the **Notification** hook for your OS and trigger it with a permission request.
- [ ] Add a `PostToolUse` hook (`Edit|Write`) that runs your formatter.
- [ ] Build `secret-guard` in your favourite language and test with a blocked and an allowed prompt.
- [ ] Add a **line-limit** hook, set it to 50 to test, then restore a realistic value.
- [ ] Write `protect-files.sh`, add your own protected patterns, and `chmod +x` it.
- [ ] Add a `SessionStart` hook with matcher `compact` that echoes a reminder.
- [ ] Try a `Stop` hook with `type: prompt` that asks whether all tasks are complete.
- [ ] Run `/hooks` and confirm each hook shows up under the right event.

---

## Related Notes

- [[Claude Code - Rules, Memory, Skills and Commands]]
- [[Claude Code - GitHub Integration]]
- [[CLAUDE.md]]
- [[Context Window]]
- [[Subagents]]
- [[Settings.json]]
