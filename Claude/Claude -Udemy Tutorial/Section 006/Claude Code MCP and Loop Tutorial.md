---
title: "Claude Code: MCP Servers, Context Management & the /loop Command"
aliases:
  - Claude Code MCP Tutorial
  - Model Context Protocol Guide
tags:
  - claude-code
  - mcp
  - tutorial
  - ai-tooling
  - automation
type: tutorial
source: Course transcript (Lectures 45-51)
status: draft
created: 2026-12-02
---

# Claude Code: MCP Servers, Context Management & the `/loop` Command

> [!abstract] What you'll learn
> - What **MCP (Model Context Protocol)** is and why it exists
> - How to install MCP servers (remote HTTP, local STDIO) and choose the right **scope**
> - Three hands-on demos: **Chrome DevTools**, **Playwright**, **Context7**
> - Multi-server real-world workflows (Jira, GitHub, Postgres, Sentry, Notion, Slack)
> - How MCP tools affect the **context window** and how to keep it lean
> - How to schedule prompts with **`/loop`**, Desktop scheduled tasks, and cloud **Routines**

## Table of Contents

- [[#1. The Problem: A Genius with No Tools]]
- [[#2. How Claude Code Works Internally]]
- [[#3. What Is MCP?]]
- [[#4. Installing MCP Servers]]
- [[#5. MCP Scopes]]
- [[#6. Practical Examples from the Docs]]
- [[#7. Demo 1: Chrome DevTools MCP]]
- [[#8. Demo 2: Playwright MCP]]
- [[#9. Demo 3: Context7 MCP]]
- [[#10. Multi-Server Workflows]]
- [[#11. MCP and the Context Window]]
- [[#12. The /loop Command]]
- [[#13. Scheduling Options Compared]]
- [[#Cheat Sheet]]

---

## 1. The Problem: A Genius with No Tools

Imagine you hire the smartest developer in the world: they know every language, framework and algorithm. But their desk has **no internet, no database access, no Jira, no GitHub, no Slack**: just a blank terminal and a text editor.

That developer is **Claude Code with its default setup**.

### Built-in ("native") tools

Claude Code works out of the box with internal tools built by the Claude Code team. It can:

- Read and write files in your project
- Execute shell commands
- Search your codebase
- Make git commits
- Browse the web to look something up

### What it *cannot* do by default

- Query your database
- Read Jira dashboards or tickets
- Interact with other products you use day to day

> [!tip] Phone analogy
> Built-in tools are like the **pre-installed apps** on a new phone (camera, gallery). **MCP servers are the apps you install yourself**, such as Netflix or Amazon, tailored to your needs.

---

## 2. How Claude Code Works Internally

Understanding this makes MCP click.

### LLM alone (e.g., chatgpt / claude.ai website)

```
User:  "Explain the code in complex.py"
LLM:   "Sorry, I can't read files. Paste the code to me."
```

You must feed everything manually.

### LLM wrapped by a coding assistant

```mermaid
sequenceDiagram
    participant U as User
    participant CC as Claude Code (wrapper)
    participant L as LLM (brain)
    participant T as Tools (Read, Edit...)
    U->>CC: "Explain complex.py"
    CC->>L: Prompt + list of available tools
    L->>CC: "Please read complex.py"
    CC->>T: Read tool
    T-->>CC: File contents
    CC->>L: Prompt + file contents
    L-->>CC: Explanation
    CC-->>U: Final answer
```

This cycle is the **agentic loop**: the LLM is the brain, and the coding assistant supplies the *hands* (tools).

### Adding MCP to the picture

With MCP you give the assistant **external tools** (GitHub, databases, Jira, ...). Without it you'd have to copy-paste Jira content into your prompt by hand. With it you can say:

> "Go to Jira, pull defect X, read the comments, understand the problem and fix it."

---

## 3. What Is MCP?

**MCP = Model Context Protocol**: an **open standard** (introduced by Anthropic) that lets Claude Code connect to external tools, databases, APIs and services in real time, through a **live two-way connection**: no copy-paste, no file uploads.

> [!question] "We already have HTTP, why a new protocol?"
> HTTP is a generic, low-level protocol. LLMs need a **special protocol** that describes *what tools exist and how to use them*. Before MCP, every vendor exposed tools their own way, causing inconsistency. MCP standardizes it, and has been adopted by nearly all AI vendors.

> [!tip] The USB-C of AI
> Just as USB lets you plug any device into any computer, MCP lets you plug **any tool or service** (database, GitHub, internal docs server) into Claude Code.

**MCP servers** expose *tool definitions* to the LLM and act as **extensions** that add extra tools to Claude Code. Once connected, Claude can query your database tables, fetch the results and use them in its work.

---

## 4. Installing MCP Servers

Official docs: **Build with Claude Code → Tools and plugins → MCP**. They list many popular servers (Figma, Notion, PayPal, Stripe, Supabase, Wix, ...) with the install command for each.

### Three transport options

| Transport | Where the server runs | Notes |
|---|---|---|
| **HTTP** | Remote location | Recommended for remote servers |
| **SSE** (Server-Sent Events) | Remote location | ⚠️ **Deprecated**; support will be removed in future MCP versions |
| **STDIO** (standard in/out) | Local process on your machine | Ideal for tools needing direct system access or custom scripts. **Default** if you don't specify a transport |

### Syntax

**Remote HTTP server**

```bash
claude mcp add --transport http <server-name> <remote-url>
```

**Local STDIO server** (Claude starts it for you via `npx`)

```bash
claude mcp add <server-name> --scope project -- npx <package>@latest
```

> [!note] The `--` separator
> Everything after `--` is the command Claude Code runs to start the local MCP server.

### Useful options for `claude mcp add`

| Option | Purpose |
|---|---|
| `--transport` | `http`, `stdio`, or `sse` |
| `--env` | Pass environment variables |
| `--scope` | `local`, `project`, or `user` (see [[#5. MCP Scopes]]) |
| `--header` | Pass auth details / tokens for secure remote connections |

### Management commands

```bash
claude mcp list              # list all configured MCP servers
claude mcp get <name>        # details of one server
claude mcp remove <name>     # e.g. claude mcp remove github
```

Inside a running session, use the slash command:

```
/mcp
```

It shows installed servers, the tools each exposes, and options like **view tools**, **reconnect**, **disable**.

---

## 5. MCP Scopes

| Scope | Available to | Shareable via version control? | Config stored in |
|---|---|---|---|
| **local** | Current project only (you) | No | Local config for that project |
| **project** | Current project | ✅ Yes | `.mcp.json` in the project root |
| **user** | All your projects on this machine | ❌ No | A file in your user home directory |

> [!tip] Which scope should I pick?
> Use **project** when you want teammates to get the same MCP setup via Git. Use **user** for personal tools you want everywhere.

### Example `.mcp.json` (project scope)

```json
{
  "mcpServers": {
    "chrome-devtools": {
      "type": "stdio",
      "command": "npx",
      "args": ["chrome-devtools-mcp@latest"],
      "env": {}
    }
  }
}
```

- `mcpServers` is **plural**: it can hold any number of servers.
- Each server has a name, `type`, `command`, `args`, and optional `env`.

---

## 6. Practical Examples from the Docs

### Sentry (monitoring): remote HTTP

Once the Sentry MCP is installed, you can ask:

- "What are the most common errors in the last 24 hours?"
- "Show me the stack trace for this error."
- "Which deployment introduced these new errors?"

Without MCP, you'd log into Sentry, analyze, and paste the output into Claude.

### GitHub

Gives *more* power than the GitHub plugin. Example prompts:

- "Review PR #123 and suggest improvements."
- "Create a new issue for the bug we just found."
- "Show me all open PRs assigned to me."

### PostgreSQL

Install with **read-only credentials** (username, password, URL, port, schema). Then:

- "What's our total revenue this month?"

Claude uses the Postgres MCP tools to run the SQL and answer.

---

## 7. Demo 1: Chrome DevTools MCP

> [!info] What it does
> Gives Claude Code the ability to **open a real Chrome browser**, navigate, fill forms, read console errors and network responses, and run performance checks. The difference is *"reading a map vs. actually driving the road."*

> [!warning] Community server
> This MCP server is built by the open-source community, **not** an official Chrome product (though it's widely downloaded).

### Setup

```bash
claude mcp add chrome-devtools --scope project -- npx chrome-devtools-mcp@latest
```

- No transport flag → **STDIO** by default.
- `npx` runs the server automatically; no manual install.
- The GitHub README shows `--scope user`; the demo changes it to **project** to share config via the repo.

Verify with `/mcp`: you should see **29 external tools** (click, close page, drag, emulate, evaluate script, fill, fill form, get console message, get network request, handle dialog, hover, lighthouse audit, list console messages, ...). You don't need to memorize them; Claude picks the right ones.

### The demo

1. Start the React app: `npm run dev` (runs on port **5173**).
2. Intentionally break `login.jsx`: change the button label from **"Sign in"** to **"Sign out"** and change a purple CSS color to black.
3. Prompt Claude Code:

```text
My React app is running at localhost:5173 and has a login form with some UI issues.
Open it, understand the issues, figure out what's wrong and fix it.
```

4. Claude asks approval, opens the browser, navigates to `/login`, finds both problems (wrong label, wrong color class) and fixes them.

### Other prompts you can use

- "Page X is loading slowly. Check the network and performance metrics."
- "My browser console shows these errors/warnings on page Y. Investigate and fix."

> [!tip]
> Instead of copy-pasting console output, just tell Claude Code which page to check, and it reads the console itself.

---

# **How Claude Code + Google Chrome DevTools + Chrome + LLM interact through MCP**

Now we're talking about a more interesting architecture: **using Claude Code as an AI coding agent that can interact with a real Chrome browser, inspect web pages, debug JavaScript, monitor network requests, and troubleshoot applications.**


The important thing to understand is that there are four distinct participants:

1. **Claude Code** – the AI coding agent and orchestrator.
    
2. **Claude LLM** – the reasoning engine.
    
3. **Chrome DevTools MCP** – the bridge that exposes browser-debugging capabilities.
    
4. **Google Chrome** – the actual browser executing your application.    

Let's follow an actual request to understand how they work together.

# **What happens when you install Chrome DevTools MCP?**

When you install Chrome DevTools MCP in Claude Code, you are essentially **registering a new browser-control server with Claude Code and making its browser-debugging capabilities available to the AI agent.**

It does not modify Chrome itself, install a Chrome extension, or automatically give Claude control of every open browser window.

## **1. Overall architecture**

Here is the architecture you should visualize:

![[Pasted image 20261202223742.png]]

One clarification about this diagram: the LLM is not physically below Chrome. It runs as a model service accessed by Claude Code. The LLM communicates with the browser indirectly through Claude Code and the MCP server.

**The LLM never needs to establish a direct connection to Chrome.**

## **2. Let's understand with a real-world example**

Imagine your React application is running at:

`http://localhost:3000`

Your Spring Boot backend is running at:

`http://localhost:8080`

You tell Claude Code:

> Open my application in Chrome. Log in, navigate to the dashboard, identify why the stock chart is not loading, inspect the network requests and fix the issue.

Now let's see what happens.

### **Step 1: Claude Code receives your request**

Claude Code sends the following context to the Claude LLM:

- Your natural-language request.
    
- Relevant project files and code.
    
- Project instructions (`CLAUDE.md`).
    
- Available MCP tool descriptions.
    
- Previous conversation context.
    

The LLM reasons:

"I need to open the application, navigate to the dashboard, inspect the browser and identify the failed request."

It decides which browser tools to invoke.

### **Step 2: LLM selects an MCP tool**

Chrome DevTools MCP exposes tools for different operations.

Examples include:

|Tool|Purpose|
|---|---|
|`navigate_page`|Navigate to a URL|
|`take_snapshot`|Inspect page structure|
|`click`|Click an element|
|`fill`|Enter text in an input|
|`list_network_requests`|Inspect network requests|
|`get_console_message`|Retrieve console messages|
|`take_screenshot`|Capture browser screenshot|
|`performance_start_trace`|Record performance trace|

These are actual Chrome DevTools MCP tool names or capabilities.

GitHub+1

The LLM chooses the appropriate tool based on your request.

### **Step 3: MCP client sends a request**

Suppose Claude decides to navigate to your application.

Claude Code sends a tool request to the MCP server.

Conceptually:

```
{
  "method": "tools/call",
  "params": {
    "name": "navigate_page",
    "arguments": {
      "url": "http://localhost:3000"
    }
  }
}
```

The MCP server receives this request.

### **Step 4: MCP server communicates with Chrome**

This is where another important technology comes into the picture.

**Chrome DevTools Protocol (CDP).**

There are two separate protocols:

|Protocol|Communication|
|---|---|
|MCP|Claude Code ↔ Chrome DevTools MCP|
|CDP|Chrome DevTools MCP ↔ Chrome|

The Chrome DevTools MCP server uses browser automation and DevTools capabilities (including Puppeteer and CDP) to interact with Chrome.

For example:

```
Claude Code
    |
    | MCP: navigate_page
    v
Chrome DevTools MCP Server
    |
    | Puppeteer / CDP
    v
Chrome Browser
    |
    | Navigate
    v
http://localhost:3000
```

Chrome executes the navigation and loads your React application.

The MCP server returns the operation result to Claude Code.

## **3. How does Chrome send information back to Claude?**

This is arguably the most important part.

Suppose the dashboard opens, but the stock chart is blank.

Chrome DevTools MCP can inspect three important sources of evidence.

|Operation|Responsible component|
|---|---|
|Understand developer requirements|Claude LLM|
|Decide which tool to invoke|Claude LLM|
|Discover available MCP tools|Claude Code / MCP client|
|Send MCP requests|MCP client|
|Execute browser automation|Chrome DevTools MCP|
|Execute JavaScript|Chrome|
|Render HTML and CSS|Chrome|
|Capture network requests|Chrome DevTools|
|Return browser observations|MCP server|
|Diagnose application errors|Claude LLM|
|Modify Java / React files|Claude Code|
|Verify the fix|Claude Code + Chrome DevTools MCP|

Notice something important:

**Chrome doesn't understand your natural-language instructions. Claude does.**

Chrome simply executes browser operations and provides observations.

## **One user request → Multiple tool calls → One intelligent workflow**

**Claude LLM** decides what needs to happen.

**Claude Code** orchestrates the work.

**MCP** standardizes communication with external tools.

**Chrome DevTools MCP** exposes browser capabilities.

**CDP** controls and inspects Chrome.

**Chrome** executes the application.

**Spring Boot** processes backend requests.

## 8. Demo 2: Playwright MCP

**Playwright** is Microsoft's open-source browser automation framework (like Selenium), widely used by QA teams for end-to-end testing.

### Playwright vs. Chrome DevTools MCP

| | Chrome DevTools MCP | Playwright MCP |
|---|---|---|
| Browsers | Chrome only | Chrome, Firefox, Safari |
| Headless mode | - | ✅ Yes |
| Tools exposed | 29 | 21 |
| Maintainer | Community | Microsoft (official) |
| Strengths | Console, network, performance debugging | Cross-browser E2E testing, screenshots, snapshots, tab management |

### Setup

```bash
claude mcp add playwright --scope project -- npx @playwright/mcp@latest
```

> [!note]
> After adding a server, **restart the Claude Code session** and run `/mcp` to see it. It won't appear in the already-running session.

### Demo prompt: crawl a site

```text
Crawl every page linked from my homepage at localhost:5173, up to one level deep.
For each page capture: page title, meta description, h1, word count, broken links
and load time. Give me a table sorted by problems found.
```

Claude found 19 linked pages, crawled them (about 5 minutes) and produced a prioritized report.

### More sample prompts

> [!example]- Reproduce a production bug
> "A user reported that clicking *Add to cart* sometimes shows a 500 error. Go to `<URL>`, click Add to cart 10 times, capture network requests and console errors, and tell me what's actually happening."

> [!example]- Walk user flows and fix errors
> "Navigate the main flows (signup, login, dashboard, settings), collect every console error and warning, then read the source code and propose fixes ranked by severity."

> [!example]- Visual regression testing
> "Take screenshots of every page at desktop, tablet and mobile sizes. Compare them to the screenshots in the `baseline` directory and tell me which pages have visual regressions and what changed."

> [!example]- Generate Playwright tests from a real walkthrough
> "Walk through my checkout flow at `<URL>` as a real user, record what you do, then generate a Playwright test file with proper assertions and waits and save it to `<folder>`."

> [!example]- Debug failing tests
> "These test scripts are failing. Run them in the browser, inspect the actual DOM at localhost:5173/login, decide whether the test or the app is broken, and fix whichever is wrong."

> [!example]- Edge-case form testing
> "Test the signup form with: empty fields, SQL injection strings, extremely long inputs, Unicode/emoji, mismatched passwords, already-taken emails. Report how the app handled each and fix any validation issues."

> [!example]- Generate documentation
> "Walk through first-time onboarding at localhost:5173, screenshot each step, document what the user sees and does, and produce a getting-started guide with screenshots in `docs/<name>.md`."

---

## 9. Demo 3: Context7 MCP

### The problem

LLMs have a **training cutoff** (often 6-12 months old). Ask about a library and Claude might:

- Know React 18 but not React 19
- Suggest **deprecated APIs**
- Miss features released last month
- Confidently produce code that no longer works

> [!quote] Key insight
> It's not a lack of intelligence: *documentation moves faster than training cycles.*

### The solution: Context7

An MCP server that:

- Indexes official docs for thousands of libraries
- Keeps docs continuously updated (latest version)
- Serves docs in a format **optimized for LLMs**, not humans
- Returns only the relevant sections, not the whole doc site

Think of it as a **live, always-fresh documentation feed** Claude can query on demand. It works for any language or framework (Python, Java, Spring Boot, ...): search the Context7 website for your library.

### Setup (remote, HTTP)

```bash
claude mcp add --transport http context7 --scope project <context7-remote-url>
```

> [!note]
> No `npx` here: it's a **remote server** hosted on the internet, so no local process runs. Get the current URL from the Context7 website or docs.

Start a new session and run `/mcp`. Context7 exposes just **two tools**:

1. **resolve-library-id**: finds the ID for the library you're working with
2. **query-docs**: fetches documentation using that library ID

### The demo scenario

A job-portal React app eagerly imports **all 18 page components** (admin, employer, ...) into the initial JS bundle, even though job seekers never visit those routes. The fix is **lazy loading** with `React.lazy` + `Suspense` using React Router v7. The code was written with v6 patterns.

**Prompt:**

```text
Using Context7, look up React Router DOM v7 docs for lazy loading routes with
React.lazy and Suspense. Then refactor App.jsx in the job portal to lazy load all
page components instead of eagerly importing them. Keep the provider nesting order
and route structure intact. Add a simple fallback for the Suspense boundary.
Use the exact API from the v7 docs. Don't rely on v6 patterns.
```

**What Claude did:**

1. Called `resolve-library-id` (library: React Router) → approved
2. Called `query-docs` with the resolved ID → approved
3. Edited `App.jsx` using `lazy` + `Suspense`
4. Ran the build → successful
5. You verify the app manually → navigation works

---

## 10. Multi-Server Workflows

The real power appears when you combine servers.

### Jira → Code → GitHub PR

**Servers:** Jira + GitHub + File System

```text
Implement the exact feature described in Jira issue 4521. Read the full ticket,
write the code, run tests, commit, and open a PR on GitHub with a proper
description and a link back to the ticket.
```

### Data-driven optimization

**Servers:** Postgres + GitHub

```text
Query our Postgres DB for the last 30 days of usage data for featureX,
cross-reference with the relevant code modules in our repo, suggest and implement
two optimizations based on the data, create a branch and commit the changes.
```

Changes are **data-driven instead of guesswork**.

### Production errors → Fix → PR

**Servers:** Sentry + GitHub: Claude reads issues/logs in Sentry, fixes the code, and raises a PR to the team lead.

### Docs → Code → Team comms

**Servers:** Notion + Slack + GitHub

```text
Read the latest product spec from this Notion page link, update the README and
relevant code files, post a summary to our engineering Slack channel, and create
a tracking issue in GitHub.
```

> [!info] File System MCP server
> By default Claude Code only accesses files inside the project. The **File System** MCP server lets it access **any folder or file** on the local machine or server.

---

## 11. MCP and the Context Window

You *can* add 100 MCP servers, thousands of tool definitions, but each LLM has a **limited context window**. So how does Claude Code cope?

### Lazy loading via Tool Search (on by default)

- **At session start:** only **tool names** are loaded (like *chapter titles, not full chapters*).
- **When needed:** the full JSON schema (inputs/outputs) of a tool is loaded **only for the tool(s) Claude actually uses**.
- Everything else stays as a one-line reference.
- Result: roughly **95% less context consumption** vs. loading everything upfront. Older Claude Code versions loaded far more metadata.

### What loads at session start?

| Component | Loaded at start | Loaded on demand |
|---|---|---|
| `CLAUDE.md` | ✅ Entire content | - |
| Skills | Metadata only (name, description) | Full content when used |
| MCP servers | Tool **names** only | Tool schemas + results when used |
| Hooks | ❌ Run **outside** the context window | - |

### Verify with `/context`

1. Start a fresh session and run `/context`: you'll see system prompt, system tools, memory files, skills, messages, free space, and the MCP tool *names* (e.g., 2 from Context7, several from Playwright, none from the disabled Chrome DevTools).
2. Ask: *"Refer to Context7 and tell me the latest React version."* (Answer in demo: **19.2.0**)
3. Run `/context` again: a new **MCP tools** entry appears (~**808 tokens** in the demo), counting what Claude sent to and received from the tools.

### Best practices

> [!success] Keep context lean
> - **Disable** MCP servers you rarely use (`/mcp` → select server → **Disable**), e.g., weekly/monthly-use servers.
> - **Monitor** MCP token usage with `/context`.
> - Start a **new session** or **compact** when context grows.
> - Rule of thumb: **split big tasks into subtasks, one session per subtask**. If subtasks can't run in parallel, stay in the same session.
> - Avoid "marathon" sessions with heavy MCP use; they degrade Claude Code's performance.

---

## 12. The `/loop` Command

`/loop` is a **bundled skill** that re-runs a prompt automatically at an interval **while your session stays open**: like a personal cron job inside Claude Code.

### Why use it?

While working you often need to check external things: Did the deployment finish? Did CI pass? Any review comments? Is the long build done? Switching away risks forgetting to come back. Combined with MCP (Playwright for URLs, Jira MCP for dashboards, ...), you can monitor all of it **without leaving Claude Code**.

### Three ways to call it

| Form | Example | Behavior |
|---|---|---|
| **Fixed interval** | `/loop 5m check the deployment status` | Runs every 5 minutes |
| **Smart interval** | `/loop check the deploy` | Claude picks 1 minute-1 hour based on the prompt, and prints the delay + reason after each iteration |
| **No args** | `/loop` | Runs the built-in **maintenance prompt** when the session is idle |

**Interval units:** `m` = minutes, `h` = hours, `d` = days.

You can also loop another skill/command:

```text
/loop 10m /review-pr 123
```

### Smart interval examples

- Active build → **short** waits
- Quiet PR with no recent comments → **longer** waits

### Built-in maintenance routine

With `/loop` alone, Claude acts as your **project caretaker** whenever the session is idle. It checks:

- Unfinished work from the conversation
- Review comments, failed CI, merge conflicts on your branch/PR
- Cleanup tasks (bug hunting, code simplification) if nothing is pending

It will **not** start new initiatives, push, or delete code unless the conversation already authorized it.

**Custom maintenance routine:** create a `loop.md` file in one of the supported locations (see the official docs). When you run bare `/loop`, Claude uses your instructions instead of the built-in ones.

### Limitations

> [!warning] Know these before relying on `/loop`
> - Tasks **only fire while Claude Code is running and the session is idle**. Close the terminal/session → scheduled tasks stop.
> - Recurring tasks **auto-expire after 7 days** (they run one final time, then are gone).
> - A **fresh session clears** all session-scoped tasks. Using `--resume` / `--continue` on the same session **restores unexpired tasks**.
> - Press **Esc** while it's waiting for the next iteration to stop/skip that iteration.

### Demo walkthrough

```text
/loop 1m check whether google.com is up and running, report back the findings
```

1. Claude uses the **`CronCreate`** tool to schedule a cron job (every minute) and asks for approval.
   - Option 1: approve each time. Option 2: approve for the rest of the session.
2. First run: HTTP **200**. Claude reports the job ID and cron expression, and notes it auto-expires in 7 days.
3. It re-runs every minute.
4. To delete a job, ask Claude to use **`CronDelete`** with the job ID.
5. **One-time reminders:** just say *"Remind me in one minute about the status meeting updates."* Claude creates a one-shot schedule that **auto-deletes** after running.
6. Exiting the session shows a warning about background work; choosing **Exit anyway** pauses all loops.

> [!tip]
> In real use, point it at your own app URL or build URL instead of google.com.

---

## 13. Scheduling Options Compared

See the official docs: **Build with Claude Code → Automation → Run prompts on a schedule**.

| Option | Runs where | Needs open session? | Local file access | Min interval | Notes |
|---|---|---|---|---|---|
| **`/loop`** | Your local machine | ✅ Yes | ✅ Yes | 1 minute | Most commonly used by developers |
| **Claude Desktop scheduled tasks** | Your local machine | ❌ No: Desktop app opens sessions itself | ✅ Yes | 1 minute | Desktop app must keep running and the **machine must stay on** |
| **Cloud Routines** | Anthropic cloud | ❌ No | ❌ No: works on a **clone of your GitHub repo** | **1 hour** | Runs autonomously with **no permission prompts**; works even when your computer is off. Can add MCP connectors |

### Setting up a Routine

1. Go to `claude.ai/code` and log in.
2. Grant access to your **GitHub repos**.
3. Click **Routines → New routine**.
4. Provide a **name**, **instructions**, the **repository**, and a **schedule**.
5. Optionally add **MCP connectors** if the routine needs them.

> [!info]
> Desktop downloads: anthropic.com → Try Claude Code → Download → Desktop option. GitHub Actions is another durable alternative mentioned for scheduling.

---

## Cheat Sheet

```bash
# ── Add servers ─────────────────────────────────────────────
claude mcp add --transport http <name> <url>                      # remote
claude mcp add <name> --scope project -- npx <pkg>@latest        # local STDIO

# ── Manage ──────────────────────────────────────────────────
claude mcp list
claude mcp get <name>
claude mcp remove <name>
```

```text
# ── In-session commands ─────────────────────────────────────
/mcp                         list servers, view tools, reconnect, disable
/context                     inspect context window usage (incl. MCP tools)
/loop 5m <prompt>            fixed-interval repeat
/loop <prompt>               smart interval
/loop                        built-in maintenance routine (or your loop.md)
```

### Remember

- **MCP = USB-C for AI**: external tools plugged into Claude Code.
- **HTTP** for remote servers, **STDIO** for local; **SSE is deprecated**.
- **Scopes:** local / project (`.mcp.json`, shareable) / user.
- **Restart the session** after adding a server.
- Only tool **names** load at start; **schemas load on demand**. Disable unused servers.
- `/loop` needs an open session, lasts **7 days**; use **Desktop** or **Routines** for durable scheduling.

---

## Related Notes

- [[Claude Code Hooks]]
- [[Claude Code Skills]]
- [[Claude Code Context Window Management]]
- [[GitHub Plugin Integration]]

> [!note] Source
> Based on course lectures 45-51: *The USB-C of AI*, *Understanding MCP Servers*, *Chrome DevTools MCP*, *Playwright MCP*, *Context7 MCP*, *MCP & Context Management*, *The loop Command*. Exact server package names and URLs should be confirmed against each project's current documentation.
