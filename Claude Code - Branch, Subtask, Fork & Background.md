---
title: "Claude Code: Branch, Subtask, Fork & Background"
aliases: [Claude Code Session Commands, Parallel Sessions]
tags: [claude-code, udemy, cli, context-management, workflow]
source: Udemy tutorial
date: 2026-11-27
status: draft
---

# 🌿 Claude Code: Branch, Subtask, Fork & Background

> [!abstract] TL;DR
> Four slash commands that let you **explore alternatives**, **delegate side jobs**, and **run work in parallel**, all without polluting your main [[Context Window]].

---

## 1. The Big Idea

Long sessions get cluttered. Every experiment, calculation, or test output eats into your [[Context Window]]. These four commands solve different versions of the same problem:

| Problem | Command |
| :-- | :-- |
| "I want to try a different approach without losing this one." | `/branch` |
| "I need a side answer, not all the noise." | `/subtask` |
| "I want a parallel copy working while I keep going." | `/fork` |
| "This job is long. Free my terminal." | `/background` |

---

## 2. Cheat Sheet

| Command | One-liner | What happens | Context impact |
| :-- | :-- | :-- | :-- |
| `/branch [name]` | *"Explore two paths."* | Clones the conversation up to now and **switches you into the new session** | New session has the history; original stays untouched |
| `/subtask <prompt>` | *"Delegate the task."* | Temporary background helper **inherits your history**, does a side job, **returns only the final answer** | Intermediate noise stays out of main context |
| `/fork [prompt]` | *"Run a copy alongside you."* | Clones the full session into an **independent background session**; you **stay** in your main one | Two sessions run in parallel |
| `/background` (or `/bg`) | *"Keep going without me."* | Pushes your **current** session to the background and **frees your prompt** | Same session, just detached |

> [!tip] Memory trick
> **Branch** = *switch* to the copy. **Fork** = *stay* while the copy runs. **Subtask** = *ask* and get one answer back. **Background** = *detach* the session you are already in.

---

## 3. Command Deep Dive

### 🌳 `/branch [name]`: Explore two paths

- Clones your conversation **up to the current point**.
- **Switches you into the new session immediately.**
- Your original session is preserved as **Approach A**; the branch becomes **Approach B**.
- Best for: testing a risky refactor, comparing two designs, "what if I tried X instead?"

```text
/branch try-redis-cache
```

> [!note] Resuming from the CLI
> For a session that is already closed, the CLI equivalent is:
> ```bash
> claude -c --fork-session
> ```

```mermaid
graph LR
    A[Main session] --> B{/branch}
    B --> C[Original: Approach A]
    B --> D[New branch: Approach B]
    D -.->|you are switched here| E((You))
```

---

### 🧩 `/subtask <prompt>`: Delegate the task

- Spawns a **temporary background helper**.
- The helper **inherits your history**, so it knows what you are working on.
- It runs the side job (e.g., a calculation, or listing the tests to write).
- **Only the final answer returns** to your main session.
- Why it matters: your main context stays **lean and focused**.

```text
/subtask list every edge case we should test for the parser
```

```mermaid
sequenceDiagram
    participant You as Main session
    participant H as Subtask helper
    You->>H: /subtask <prompt> (history inherited)
    Note over H: Works through steps,<br/>noise stays here
    H-->>You: Final answer only
```

> [!success] Best use
> Anything where you want the **result, not the journey**.

---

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

---

### 🌙 `/background` (or `/bg`): Keep going without me

- Pushes your **current** long-running session into the background.
- **Immediately frees your terminal prompt.**
- Best for: a full test suite run, a big build, any long task.

```text
/bg
```

> [!warning] Don't confuse with `/fork`
> `/background` moves **this** session away. `/fork` makes a **copy** and leaves the original with you.

---

## 4. Side-by-Side Comparison

| Feature | `/branch` | `/subtask` | `/fork` | `/background` |
| :-- | :-: | :-: | :-: | :-: |
| Creates a copy of the session | ✅ | ✅ (temporary) | ✅ | ❌ |
| You switch into it | ✅ | ❌ | ❌ | ❌ |
| Runs in the background | ❌ | ✅ | ✅ | ✅ |
| Inherits your history | ✅ | ✅ | ✅ | n/a (same session) |
| Returns only a final answer | ❌ | ✅ | ❌ | ❌ |
| Frees your terminal | ❌ | ❌ | ❌ | ✅ |
| Main-context protection | ✅ | ✅✅ | ✅ | n/a |

---

## 5. Which One Should I Use?

```mermaid
flowchart TD
    S([What do you need?]) --> Q1{Try a different approach<br/>and work in it?}
    Q1 -->|Yes| BR[/branch/]
    Q1 -->|No| Q2{Need just one answer<br/>from a side job?}
    Q2 -->|Yes| ST[/subtask/]
    Q2 -->|No| Q3{Want a parallel copy<br/>while you keep working?}
    Q3 -->|Yes| FK[/fork/]
    Q3 -->|No| BG[/background/<br/>current task is long]
```

---

## 6. Real-World Scenarios

| Scenario | Use | Why |
| :-- | :-- | :-- |
| Compare a SQL vs NoSQL design | `/branch` | Keep both paths alive |
| Need a list of test cases, not the reasoning | `/subtask` | Only the answer returns |
| Investigate a bug while you keep coding | `/fork` | Parallel and independent |
| Full test suite takes 10 minutes | `/bg` | Terminal freed instantly |

---

## 7. Screenshots to Capture

> [!todo] Add from the video
> - ![[branch-before-after.png]] : terminal before and after `/branch`
> - ![[subtask-result.png]] : the helper returning its final answer
> - ![[fork-parallel.png]] : main session with a fork running
> - ![[background-prompt-freed.png]] : prompt available after `/bg`

---

## 8. Key Takeaways

- ✅ **Branch** switches you into a copy; **Fork** leaves you where you are.
- ✅ **Subtask** protects your context by returning *only the final answer*.
- ✅ **Background** detaches the *current* session so you can keep typing.
- ✅ All of these copies **inherit your history**, so you do not need to re-explain.
- ✅ Closed session? Use `claude -c --fork-session` to branch from it via the CLI.

---

## 9. Self-Quiz

1. Which command switches you into the new session automatically?
2. Which command returns only the final answer and hides the intermediate work?
3. What is the difference between `/fork` and `/background`?
4. Which CLI flag combination forks a closed session?

<details>
<summary>Answers</summary>

1. `/branch`
2. `/subtask`
3. `/fork` copies the session and you stay in the original; `/background` moves the *current* session out of the way.
4. `claude -c --fork-session`

</details>

---

## 10. Practice Exercise

- [ ] Start a session and discuss a small design problem.
- [ ] Run `/branch alt-design`, take the alternative path, then switch back.
- [ ] Run `/subtask` to generate a list of edge cases and note how little lands in your main context.
- [ ] Run `/fork` with a prompt, keep working, then check on the fork.
- [ ] Start a long task and send it away with `/bg`.

---

## Related Notes

- [[Context Window]]
- [[Claude Code Basics]]
- [[Slash Commands]]
- [[Subagents]]
