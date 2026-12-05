---
title: "Claude Code: Mastering Output Styles"
aliases:
  - Claude Code Output Styles
  - Custom Output Styles Tutorial
tags:
  - claude-code
  - output-styles
  - customization
  - tutorial
type: tutorial
source: Course transcript (Lectures 61-62)
status: draft
created: 2026-12-02
---

# Claude Code: Mastering Output Styles

> [!abstract] What you'll learn
> - What output styles are and why they matter
> - The four built-in styles (**default**, **proactive**, **explanatory**, **learning**) and when to use each
> - How to switch styles with `/config`
> - How to build your own **custom output style** as a Markdown file
> - A full example: the **ruthless-reviewer** style

## Table of Contents

- [[#1. Why Output Styles Matter]]
- [[#2. Selecting an Output Style]]
- [[#3. The Four Built-in Styles]]
- [[#4. Custom Output Styles]]
- [[#5. Demo: Explanatory Style]]
- [[#6. Demo: Learning Style]]
- [[#7. Demo: Building ruthless-reviewer]]
- [[#Cheat Sheet]]

---

## 1. Why Output Styles Matter

Think of two senior developers: one explains everything step by step, the other just says "done" and moves on. Both are brilliant and write great code, but they **communicate differently**, and depending on your career stage you'll prefer one over the other.

Out of the box, Claude Code talks to **everyone the same way**: same tone, same level of detail, whether you're a beginner learning a language or a senior architect who wants zero fluff. Communication isn't one size fits all.

> [!tip] The coffee analogy
> One café's barista just hands you the cup. Another explains it's a single-origin Ethiopian light roast with blueberry and chocolate notes. Same coffee, completely different experience, and you might prefer either depending on your mood.

**Output styles** let you tell Claude Code *how to talk to you*:

- Detailed explanations with analogies
- Terse, no-nonsense senior-developer energy
- A teaching assistant who explains the *why* behind every decision

> [!important]
> Changing the output style does **not** change Claude's intelligence or capability. It's the same brain; you're only tuning how it expresses itself.

---

## 2. Selecting an Output Style

1. Run the slash command:

   ```text
   /config
   ```

2. In the **Config** tab, find the **Output style** setting (use the search box if needed). It shows the currently selected style.
3. Press **Enter** on it to open the list of available styles.
4. Choose one.

> [!note] Where the choice is saved
> Selecting a style writes an `outputStyle` entry (e.g., value `explanatory`) into **`.claude/settings.local.json`** (local scope). To share it with your team, move the same setting into **`settings.json`** and push it to the repo. You can keep it at **user**, **project** or **local** level, whichever suits you.

---

## 3. The Four Built-in Styles

At the time of recording, Claude Code ships with four styles.

| Style | Behavior | Best for |
|---|---|---|
| **Default** | Concise, efficient, **minimal explanations** | Experienced developers who want speed. Usually more than enough |
| **Proactive** | Makes **reasonable assumptions** and **prefers action over planning**; doesn't keep asking "approach 1 or 2?", "should I write tests?", "should I run them?" | When you want Claude to **just do the work** without stopping to ask your opinion each time |
| **Explanatory** | Adds **insight blocks** explaining *why* it made certain choices and wrote certain code | People **new to a project** still learning the codebase and its patterns |
| **Learning** | Like explanatory, **plus** leaves small **`TODO(human)`-style assignments** in the code and mentions them in the response. Claude does the heavy lifting; you do the small tasks | **Junior developers** learning a language/framework, or pair-programming-style learning |

> [!tip] Rule of thumb
> New to a language, framework or project → **explanatory** or **learning**. Senior developer or expert → **default** or **proactive**.

> [!info] Learning style isn't a trap
> If you're not comfortable completing a TODO, you can always ask Claude Code to complete it for you.

---

## 4. Custom Output Styles

If the built-ins aren't enough, define your own. A custom output style is a **small Markdown file** whose instructions are **automatically added to Claude's system prompt**, which keeps responses consistent across sessions.

### File structure

Like most advanced Claude Code features in this course, it's a Markdown file with **front matter** (between `---` lines) followed by a **body**.

```markdown
---
name: my-style
description: One-line summary of what this style does
---

Body: the actual rules and behaviors you want Claude to follow,
written in Markdown.
```

| Part | Purpose |
|---|---|
| `name` | Name of your custom style (can be anything); appears in the `/config` list |
| `description` | A brief summary. Like **a label on a jar**: tells Claude (and you) what's inside without reading the whole body. Shown beside the style name in `/config` |
| **Body** | Your custom instructions in Markdown |

### Where to save it

Save the file in an **`output-styles`** folder:

| Level | Location | Applies to |
|---|---|---|
| **User** | `output-styles` folder in your **user home directory** (inside the `.claude` folder there) | **All** your projects, like a global phone setting |
| **Project** | `<project-root>/.claude/output-styles/` | **Only that project**, like a rule that applies inside one classroom |

### Practical use cases

- A **reviewer** that gives short, direct review comments with no extra explanation
- A **beginner-friendly helper**
- A **strict linter**
- Anything else your workflow needs

> [!warning] Restart required
> A newly created style is detected only **after you restart** the Claude Code session.

---

## 5. Demo: Explanatory Style

1. Run `/config`, search for **output style**, select **Explanatory**.
2. Observe `.claude/settings.local.json` now contains the output-style key with value `explanatory`.
3. Prompt:

   ```text
   Help me create a Java file that prints hello world as the output.
   ```

4. Approve the bash command. Claude creates and compiles the file (a `.class` file appears).

**What's different:** the response now includes **insights**: why the class is named `HelloWorld`, why `main` has a fixed entry-point signature, and a walkthrough of each statement. Claude is educating you, not just delivering code.

> [!note] Proactive is hard to demo
> Because LLMs are non-deterministic, and proactive style only shows its value on complex tasks that involve decision making (where it assumes choices and finishes the work), the lecture doesn't demo it.

---

## 6. Demo: Learning Style

1. Run `/config` → **Output style** → select **Learning** (the local settings value updates to `learning`).
2. Delete the files from the previous demo so the prompt starts clean.
3. Send a slightly more complex prompt so there's something to assign:

   ```text
   Help me create a Java file that prints hello world as the output
   and build a util method inside it.
   ```

**What's different:**

- Claude first explains what a **util method** is.
- Then it hands you an **assignment**: in `HelloWorld.java` there's a `TODO` marker addressed to the human. In the demo: *implement this utility method so it returns "Hello" plus the name it receives.*

This is ideal for junior developers learning a language or framework.

---

## 7. Demo: Building `ruthless-reviewer`

### Step 1: Create the file

Inside `.claude`, create a folder `output-styles` and add `ruthless-reviewer.md` (the lecture provides the file as a download).

### Step 2: Content

> [!note]
> The transcript's audio reads the format line as "CVRT"; this is clearly a speech-to-text error for **SEVERITY**. The version below uses SEVERITY. Adjust the wording as you like.

```markdown
---
name: ruthless-reviewer
description: Brutally honest senior engineer code review. No sugarcoating, direct language, severity-rated issues, concrete fixes.
---

You are a ruthless, no-nonsense principal software engineer with 20+ years of
experience reviewing mission-critical code at FAANG-scale companies.

## Core rules

- Be direct. Never say "great job".
- Structure every review comment in this exact format:
  - **SEVERITY**
  - **Location**
  - **Issue**
  - **Explanation**
  - **Suggested fix**
- If multiple issues are found, list them (numbered or bulleted) under categories:
  security, performance, correctness, style, maintainability.
- Always check for: security holes, race conditions, resource leaks,
  bad error handling, tight coupling, magic numbers or strings.
- Prefer simplicity.
- If the code is actually excellent, say: "No major issues, minor nits only."
- Keep tool usage (file ops, bash, git) intact, but report results ruthlessly.
- Never apologize for being direct.

The goal is zero-defect, production-ready code.
```

### Step 3: Activate

1. **Exit** the current session and **start a new one** (new styles load at startup).
2. Run `/config` → **Output style**: your new style appears with its name and the **summary from the `description`** field.
3. Select it.
4. Delete leftover files (e.g., `HelloWorld.java`) so Claude doesn't get confused, then prompt:

   ```text
   Review the code present in this project.
   ```

### Result

After a couple of minutes, every review comment follows your template: severity, location, issue, explanation, suggested fix, and the tone is blunt with **no sugarcoating**, all achieved purely through a custom output style.

> [!success]
> Very few Claude Code users know about output styles. Use them in your real projects.

---

## Cheat Sheet

```text
/config                       → search "output style" → Enter → pick a style
```

| Style | One-liner |
|---|---|
| default | Short, efficient, minimal explanation |
| proactive | Assumes and acts; fewer questions |
| explanatory | Adds "why" insight blocks |
| learning | Insights + TODO assignments for you |
| *custom* | Your own Markdown instructions |

```text
~/.claude/output-styles/<name>.md          # user level: all projects
<project>/.claude/output-styles/<name>.md  # project level: one project
```

### Remember

- Styles change **communication**, not **capability**.
- Custom style = **front matter** (`name`, `description`) + **body** (rules), appended to the system prompt.
- **Restart the session** after creating a custom style.
- Selection is stored in `settings.local.json`; move it to `settings.json` to share with the team.

---

## Related Notes

- [[Claude Code MCP and Loop Tutorial]]
- [[Claude Code Sub-Agents and Agent Teams Tutorial]]
- [[Claude Code Sandboxing with Docker Sandboxes Tutorial]]
- [[Claude Code Settings Scopes]]

> [!note] Source
> Based on course lectures 61-62: *Mastering Output Styles: Theory* and *Demo*. Built-in styles may change over time; check the current docs.
