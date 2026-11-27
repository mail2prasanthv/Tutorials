---
title: "Claude Code + GitHub Integration"
aliases: [Claude Code GitHub, "@claude bot", Claude Code Section 20-30]
tags: [claude-code, github, git, github-actions, worktrees, statusline, udemy]
source: Udemy tutorial, lectures 20 to 30
date: 2026-11-27
status: draft
---

# 🐙 Claude Code + GitHub Integration

> [!abstract] TL;DR
> Connect Claude Code to GitHub and it can **read issues, write fixes, create branches, open PRs and review them**. You stay in charge: **you review before anything merges to `main`**.
> This note covers 3 integration modes, the `@claude` bot, git worktrees, and the status line.

---

## 0. Lecture Map

| # | Lecture | Core idea |
| :-: | :-- | :-- |
| 20 | Three ways Claude Code meets GitHub | Terminal, GitHub Actions bot, headless mode |
| 21 | JobPortal UI demo app | Practice project with planted bugs |
| 22 | Init, commit and push | Plain-English Git |
| 23 | `commit-commands` plugin | `commit-push-pr`, CLAUDE.md git rules |
| 24 | Issue to PR | Plan mode, then fix, then PR |
| 25 | Git worktrees | Parallel sessions |
| 26 | Setting up `@claude` | `/install-github-app` |
| 27 | The two workflow files | `claude.yml`, `claude-code-review.yml` |
| 28 | `@claude` bot demo | Tag, fix, auto-review |
| 29 | Status line | Dashboard at the bottom of the terminal |
| 30 | Memes | Lessons about over-reliance |

---

## 1. Three Ways Claude Code Meets GitHub (Lecture 20)

> [!example] The "Monday morning" scenario
> A wall of issues, PRs waiting for review, a bug nobody touched since Friday, and 3 new tasks. Claude Code behaves like a teammate who never sleeps.

| | 🖥️ Terminal | 🤖 GitHub Actions bot | ⚙️ Headless mode |
| :-- | :-- | :-- | :-- |
| **Runs on** | Your machine | GitHub servers | Your scripts and pipelines |
| **Trigger** | You type a prompt | Tag `@claude` in an issue or PR | A script or pipeline step |
| **Best for** | Day-to-day Git work | Team workflows and reviews | Automation, CI/CD, batch jobs |
| **Example** | Fix the bug nobody touched | Hand a PR to Claude for review | Checks you run again and again |

```mermaid
graph TD
    C[Claude Code] --> T["Terminal: you type prompts"]
    C --> A["GitHub Actions: tag @claude"]
    C --> H["Headless: claude -p in scripts"]
    T --> G[(GitHub repo)]
    A --> G
    H --> G
```

> [!tip] Headless in one line
> `claude -p "your prompt"` runs a single prompt, prints the result and **exits** (no interactive session).

---

## 2. The Practice App: JobPortal UI (Lecture 21)

- React + JavaScript app, built with Claude Code over **more than a day of iteration** (complex apps are not one-prompt jobs).
- **No backend, no database.** Data lives in the browser or in memory.
- Instructor's public repo: user `eazybytes`, repo `job-portal-ui`. You can use **your own app** instead.

### Setup

```bash
node -v          # confirm Node is installed
npm install      # downloads libraries into node_modules (from package.json)
npm run dev      # starts the app on port 5173
```

Stop the app with `Ctrl+C`. A PDF in the download explains setup.

### Roles

| Role | Can do |
| :-- | :-- |
| 👤 Job seeker | Profile (photo, email, phone, bio, resume), apply, save, withdraw |
| 🏢 Employer | Post jobs, view own company postings |
| 🛡️ Admin | Manage companies and employers, read Contact Us messages |

> [!warning] Intentional defects
> The app has planted bugs so you can fix them with Claude Code. Complete your profile to 100% before testing apply and save.

> [!tip] Workflow tip
> Use **two terminals**: one runs the app, the other talks to Claude Code.

---

## 3. Zero to GitHub: Init, Commit and Push (Lecture 22)

### Prerequisites

- [ ] Git installed
- [ ] GitHub CLI (`gh`) installed
- [ ] GitHub account, logged in locally

```bash
gh auth status   # should show: logged in, active account
```

### The flow (all in plain English)

| Step | Prompt | What Claude ran |
| :-: | :-- | :-- |
| 1 | "initialize the Git inside this repo" | `git init` |
| 2 | `! git status` (the `!` enters **bash mode**) | Shows untracked files |
| 3 | "commit and push all the changes into a remote repo" | `git remote -v` found **no remote** |
| 4 | "I don't have any, please create one" | `gh auth status`, then `gh repo create` |
| 5 | "Why PDF file not pushed?" | Claude admitted it missed it, added and pushed |

```mermaid
flowchart LR
    A["git init"] --> B["git status: untracked"]
    B --> C["commit"]
    C --> D{"Remote exists?"}
    D -- No --> E["gh repo create"]
    D -- Yes --> F["push"]
    E --> F
```

> [!warning] Keep the repo **public**
> Public repos run GitHub Actions free. Private repos may need a paid **GitHub** plan (not Claude). Later exercises depend on this.

> [!note] Good to know
> - A hidden `.git` folder = project is tracked.
> - Repo name defaults to the project name unless you specify one.
> - The repo's contributors list shows your username plus **ClaudeBot**.

---

## 4. Commit to PR in One Command (Lecture 23)

### Prompts that replace Git commands

| Instead of | Say |
| :-- | :-- |
| `git status` | "show me a summary of all uncommitted changes" |
| `git commit` + `git push` | "commit and push the changes with a descriptive message" |

### Update `CLAUDE.md` first

> [!important] Onboard Claude like a new developer
> Claude reads `CLAUDE.md` before committing, branching or opening PRs and follows your conventions automatically.

What the instructor added to `CLAUDE.md`:

| Section | Content |
| :-- | :-- |
| Repository structure | Folders and their purpose |
| Where to look | e.g. new page goes here, new route registered there |
| Branch naming | `feature/...`, `fix/...`, `docs/...` |
| Branch rules | Branch off `main`, keep short-lived, open a PR when ready, delete after merge |
| Commit prefixes | `feature`, `fix`, `docs`, `chore`, `refactor`, `style` |
| Commit style | Present tense, lowercase, no period, subject under 72 chars, body for non-obvious changes |
| Also | PR standards, coding standards, naming conventions, ESLint rules, test/lint/build commands |

### The `commit-commands` plugin

```text
/plugins  →  Discover  →  commit-commands  →  Enter
```

1. `/plugins` has tabs: **Discover**, **Installed**, **Marketplaces** (default: `claude-plugins-official`; you can add others).
2. Choose scope: **user**, **project** or **local** (instructor chose *project*).
3. Verify: `.claude/settings.json` shows the plugin set to `true`.
4. Run `/reload-plugins` (or restart the session).

| Command | Does | Pushes? |
| :-- | :-- | :-: |
| `commit` | Local commit with generated message | ❌ |
| `commit-push-pr` | Commit, push to a **new branch**, open a **pull request** | ✅ |
| `clean-gone` | Deletes local branches whose remote branch was deleted (marked "gone") | n/a |

### Demo result

- Claude created branch `docs/explain-claude-md`, so **CLAUDE.md conventions were followed**.
- It initially skipped the `.claude` folder; a follow-up prompt pushed it (prefix `chore`; CLAUDE.md change got `docs`).
- On GitHub: review the PR, **Squash and merge**, then ask Claude to delete the branch locally and remotely.

> [!success] Final state
> Merged into `main`, local back on `main`, only `main` remains remotely.

---

## 5. Bug Found? Issue to PR in Minutes (Lecture 24)

**Scenario:** QA raises Issue #2: the footer's *Cookie Policy* link has no hover tooltip.

```mermaid
flowchart TD
    A["Issue #2 on GitHub"] --> B["git branch + git pull on main"]
    B --> C["PLAN MODE: Shift+Tab"]
    C --> D["Claude reads issue, background agents explore and plan"]
    D --> E["Answer clarifying questions, review plan"]
    E --> F["Switch to AUTO mode, implement on new branch"]
    F --> G["YOU test manually in browser"]
    G --> H["Prompt: commit, push, open PR"]
    H --> I["Review PR, Squash and merge"]
    I --> J["Cleanup: prune, delete local branch"]
```

### Step 1: Investigate (plan mode, no edits)

> [!quote] Prompt pattern
> "Read git issue number 2. I want a fix with a tooltip in sync with the website design style. Investigate the code base and tell me the **root cause**, which file, which method and why it fails. Check whether the same pattern exists elsewhere. **Do not edit any files yet.**"

- Claude ran `gh issue ...` and launched **background agents** (explore, then plan).
- It found the same problem on **4 footer links** and asked scope questions (only Cookie Policy vs all; tooltip only vs real pages).
- Answers differ per run because LLMs are **non-deterministic**. That is fine.

### Step 2: Implement (auto mode)

> [!quote] Prompt pattern
> "The plan looks good. Create a branch off the latest main and implement the fix following CLAUDE.md. **Do not start the app, do not test, do not hit any endpoint.** I will validate manually. **Do not commit, push or open a PR** until I say so."

Branch created: `fix/footer-legal-link-tooltips`.

### Step 3: Ship

> [!quote] Prompt pattern
> "The fix is validated. Commit with a conventional commit message, push the branch and open a PR. The body should cover root cause, the fix and standard details. **Do not merge.**"

PR #3 opened. Squash and merge closes the **issue automatically**; delete the remote branch on GitHub.

### Step 4: Cleanup

> [!quote] Prompt pattern
> "PR merged and remote branch deleted. Switch to main and pull latest **with prune**, delete the local branch, then show `git branch -a` and `git log -3`."

### Best practices from this lecture

> [!tip] Rules to live by
> - 🚫 **Never ask Claude to fix a bug directly.** Plan first.
> - 🧪 Tell Claude **not to test, commit or push** until you approve.
> - ⚠️ If Claude asks "proceed in auto or edit mode?" after the plan, press **Esc** and give your own prompt (or pick the custom option), otherwise you lose the chance to add your constraints.
> - 👀 Never push to GitHub until you are satisfied with the fix.

---

## 6. Git Worktrees: Parallel Claude Sessions (Lecture 25)

**Problem:** 10 tasks on Monday. Working in one folder causes file conflicts, mixed changes and branch confusion.

**Worktree:** a separate branch **and** a separate working folder from the same repo. Each has its own files and branch, but shares **git history and the remote**.

```mermaid
graph TD
    R[(Repo: history + remote)] --> W1["Worktree 1: fix/terms-of-service-tooltip"]
    R --> W2["Worktree 2: fix/privacy-policy-tooltip"]
    W1 --> S1["Claude session 1"]
    W2 --> S2["Claude session 2"]
```

```bash
claude --worktree fix/terms-of-service-tooltip   # named
claude --worktree                                # random name
```

- Folders live in `.claude/worktrees/<branch-name>/`.
- You can also say "start a worktree" in plain English inside a session.

A **branch** is a pointer to a line of commits in your repo's history. A **worktree** is a separate folder on disk where a branch is checked out. They solve different problems, which is why they get confused.

||Branch|Worktree|
|:--|:--|:--|
|**What it is**|A named pointer to a line of commits|A separate working folder with its own checked-out files|
|**Lives in**|The repo's history (`.git`)|A directory on your disk|
|**Created with**|`git branch x` or `git checkout -b x`|`git worktree add ../x x`|
|**Files on disk**|One set of files; switching branches **replaces** them|One set of files **per worktree**, all present at once|
|**Active at once**|Only one branch checked out per folder|Several branches checked out **simultaneously**, one per folder|
|**Uncommitted work**|Carried along or blocks the switch (stash needed)|Stays isolated in its own folder|
|**Shares history and remote**|Yes|Yes (same `.git` data)|
|**Needs a branch?**|It is the branch|Yes, each worktree needs its own branch checked out (two worktrees cannot hold the same branch)|

```mermaid
graph TD
    subgraph "Branches only"
    F1["One folder"] -->|"git switch"| B1["main"]
    F1 -->|"git switch"| B2["fix/a"]
    end
    subgraph "Branches + worktrees"
    R[(Repo history)] --> W1["Folder 1: main"]
    R --> W2["Folder 2: fix/a"]
    R --> W3["Folder 3: fix/b"]
    end
```

**Analogy:** a branch is a _chapter_ in a book. A worktree is a _separate desk_ where you keep one chapter open. With only branches, you swap chapters on one desk and must clear it each time. With worktrees, each chapter stays open on its own desk.

**Why it matters with Claude Code:**

- With branches only, two Claude sessions in the same folder edit the **same files**, causing conflicts and mixed changes.
- With worktrees, each session has its **own folder**, so they can work in parallel (the lecture 25 scenario).

**Rule of thumb:** use a branch to organise changes in history. Add a worktree when you need two branches **open at the same time** without stashing or conflicts.

### Demo

| Session | Issue | Result |
| :-- | :-- | :-- |
| 1 | #4 Terms of Service tooltip | PR created |
| 2 | #5 Privacy Policy tooltip | PR #6 created |

- Jump between terminals, approve edits, then say "fix looks good, continue with next steps" (in real life, **only after testing**).
- **Lead reviews with Claude:** "review PR 7" gave a verdict like *ready to merge, minimal, consistent*.
- On merge, issues auto-close.

### Exiting a worktree

```text
exit  →  Keep worktree  /  Remove worktree
```

> [!warning] Remove only after merging
> Choosing **Remove** deletes the folder, and uncommitted changes and commits are lost. It is the better choice once the work is merged.

> [!note] Manual cleanup
> Remote worktree branches are **not** deleted automatically. Ask: "remove all worktree branches in remote as well", approve, and then `git pull` on `main`.

---

## 7. Setting Up the `@claude` Bot (Lecture 26)

### Why a bot?

- Lives **inside** the GitHub repo, so anyone (scrum master, product owner, QA) can use it without a local setup.
- Answers questions about code, architecture and design decisions.
- Reads issues, implements fixes, opens PRs, reviews PRs.
- Example comments: "@claude explain this issue, what is its severity, how many hours to fix?" or "@claude fix this".

```mermaid
sequenceDiagram
    participant U as Person
    participant G as GitHub
    participant A as GitHub Action (Linux VM)
    participant C as Claude Code
    U->>G: Comment "@claude fix this"
    G->>A: Workflow detects mention
    A->>C: Start session with repo, CLAUDE.md, comments
    C->>G: Progress comment, branch, commit, PR
    U->>G: Review and merge
```

### One-time setup

1. In a Claude session run **`/install-github-app`**.
2. Choose the **current repository**; a browser opens (be logged into GitHub).
3. Install the **Claude GitHub app** on *selected repositories only* (e.g. `jobportal-ui`).
4. Back in the terminal, press Enter and pick workflows (both selected by default):
   - ✅ `@claude` in issues and PR comments
   - ✅ Automatic code review on new PRs
5. Choose auth: **long-lived token from your Claude subscription** (instructor's choice) or a **new API key**.
6. Claude opens a PR adding the two workflow files under **`.github/workflows/`**. **Squash and merge** it.

> [!important] Credentials
> The workflows need an Anthropic credential stored as a **GitHub secret**. The demo used a secret named `CLAUDE_CODE_OAUTH_TOKEN` (Settings, then Secrets and variables, then Actions).

---

## 8. The Two Workflow Files, Explained (Lecture 27)

> [!info] Background
> A **GitHub Action workflow** is a YAML file defining *what event* triggers *which jobs*. Jobs run in a **Linux virtual machine**. Run `git pull` locally to see `.github/workflows/`.

### `claude.yml`: the `@claude` responder

| Part | Meaning |
| :-- | :-- |
| `name` | Any label (here "Claude Code") |
| `on` triggers | Issue comment created, PR review comment created, issue opened or assigned, PR review submitted |
| Job condition | Runs only if the text contains **`@claude`** |
| Permissions | Read repo contents, PRs, issues; ID token; actions (read) |
| Step 1 | Checkout repo (**fetch depth 1**: latest commit only) |
| Step 2 | Run **Anthropic's Claude Code action** with the OAuth token from secrets |
| Prompt | Optional. If omitted, the user's **comment becomes the prompt** |

### `claude-code-review.yml`: the auto reviewer

- Triggers on PR **opened, synchronized, ready for review, reopened**.
- Checks out the repo, then runs the Claude Code action, **installs the `code-review` plugin** from a marketplace URL, and runs the `/code-review` command with the repo and PR number.

What the `code-review` command instructs (step by step):

1. A **Haiku agent** checks whether the PR is closed, draft, or needs no review, and stops if so.
2. A Haiku agent lists the relevant `CLAUDE.md` **file paths** (root plus changed directories).
3. A **Sonnet agent** summarises the PR changes.
4. **Four agents run in parallel**, each reviewing independently and returning issues.

### ✏️ Edits required to make it work end to end

> [!warning] Without these, review runs but **cannot post comments back**
> | Change | Where |
> | :-- | :-- |
> | Pass `github_token` (the per-workflow token GitHub creates) | Action `with` block |
> | Set `track_progress: true` | Action `with` block |
> | Raise `pull-requests` and `issues` permissions from **read to write** | `permissions` (both files) |

```yaml
# Sketch of the edits (names as used in the lecture; compare with your generated file)
permissions:
  pull-requests: write
  issues: write
# ...
with:
  claude_code_oauth_token: ${{ secrets.CLAUDE_CODE_OAUTH_TOKEN }}
  github_token: ${{ secrets.GITHUB_TOKEN }}
  track_progress: true
```

Then commit and push the two changed files to `main` (the instructor used plain `git add .`, `git commit -m "chore claude workflow updates"`, `git push`).

> [!tip] Ideas to extend
> Trigger only for certain file paths, or only for first-time or external contributors.

---
![[Pasted image 20261127173954.png]]
## 9. Tag It, Fix It, Review It: Demo (Lecture 28)

**New defect:** *Contact Us* link has no hover text.

| Step | What happens |
| :-: | :-- |
| 1 | Create the issue (title, description, screenshot). |
| 2 | Comment **`@claude - fix this`** (a QA person creates, a PO or scrum master tags). |
| 3 | Claude reacts with an emoji, then posts **progress comments** (`track_progress` at work). |
| 4 | `claude.yml` runs: checkout, new session, processes your comment. |
| 5 | Claude pushes a branch; commit is by the **GitHub Actions bot**. |
| 6 | Click **Create PR** and the second workflow auto-reviews it. |
| 7 | Review comments: summary, positives, pre-existing minor issues, verdict "ready to merge". |
| 8 | Human lead reviews, **Squash and merge**, `git pull`, test locally. |

> [!bug] Branch naming ignored CLAUDE.md
> The bot did not follow the naming rules because the comment did not mention them. Fix by adding: *"Please follow the guidelines in CLAUDE.md."*

> [!tip] In a real team
> Pull the bot's branch locally or deploy it to a dev environment, verify, **then** create the PR.

### Custom review prompt (instead of the plugin)

Remove the plugin marketplace and plugin lines, then supply your own `prompt`: repo, PR number, and instructions such as *review for code quality, bugs, performance, security, test coverage; use the repo's CLAUDE.md; be constructive; leave the review with `gh pr comment`*. The instructor committed this commented-out as a reference.

### Headless mode in CI/CD

`claude -p "prompt"` starts a headless session and exits after processing. Works like the demos above; only the invocation differs. Good for DevOps pipelines and scripts.

---

## 10. The Status Line (Lecture 29)

> [!abstract] Idea
> A persistent strip at the bottom of Claude Code, like a **car dashboard**, showing what you care about: model, context used, cost, git branch, session time.

### How it works

```mermaid
flowchart LR
    CC["Claude Code"] -- "JSON via stdin: model, cost, context %, dir, session id" --> S["Your script (bash, Python, Node, PowerShell)"]
    S -- "text via stdout" --> CC
    CC --> BAR["Status bar at bottom"]
```

### Two ways to set it up

| | Approach 1: `/statusline` | Approach 2: manual |
| :-- | :-- | :-- |
| How | `/statusline show model name and context percentage with a progress bar` | Write your own script, then edit `settings.json` |
| Script | Claude writes it (e.g. `statusline.sh`) | You write it (e.g. `.claude/statusline-command.sh`) |
| Config | Claude edits settings for you | `statusLine` with `type: command` and the script path |
| Control | Quick | Full |

> [!bug] Gotcha from the demo
> The script landed in the project, but Claude wrote the `settings.json` change in the **user** home directory. Say explicitly: *"develop the logic in the project directory and update the **project** `settings.json`."*

> [!tip] Where to put config
> Use the **project** `.claude/settings.json` if you want to push the status line to GitHub for the team.

### Manual example shows

Model name, current directory, **git branch**, context used %, session cost (USD), session duration.

- Field names (e.g. `model.display_name`, `context_window.used_percentage`) are listed in the official docs: **Configuration, then Customize status line**.
- Not sure what the script does? Ask Claude to explain it line by line.

### Notes

> [!warning]
> - **Windows:** shell scripts need **Git Bash**; see the official docs.
> - **Cost** is computed locally from token usage and only matters for **pay-per-token** use. It does not apply to Pro or Max plans. Remove it if it worries you.
> - **Refresh interval:** by default the bar updates on Claude Code events. Setting `refreshInterval` to `2` updates every 2 seconds, but runs your script constantly and can **hurt performance**. Use sparingly.
> - Popular open-source status line repos exist if you want ready-made designs.

---

## 11. Memes, With a Message (Lecture 30)

> [!quote] Takeaways behind the jokes
> - 🧠 **Keep your coding skills sharp.** If Claude is down or misbehaving, you still need to fix things.
> - 👀 **Don't be a pure vibe coder.** Reviewing Claude's code with Claude is not enough; review it yourself.
> - 🧑‍💻 **Technical knowledge still matters** to scale and make apps enterprise-ready (e.g. workflows, GitHub setups).
> - 🤝 Claude saves time so you can focus on **clients, requirements and innovation**.

---

## 12. Master Cheat Sheet

| Goal | Do this |
| :-- | :-- |
| Check GitHub login | `gh auth status` |
| Run a bash command inside Claude | Prefix with `!` |
| Enter plan mode | `Shift+Tab` |
| Install plugins | `/plugins`, then `/reload-plugins` |
| Commit, push and PR in one step | `/commit-push-pr` (from `commit-commands`) |
| Clean stale local branches | `clean-gone` |
| Parallel isolated sessions | `claude --worktree <branch>` |
| Install the GitHub bot | `/install-github-app` |
| Ask the bot for help | Comment `@claude ...` in an issue or PR |
| One-shot scripting | `claude -p "prompt"` |
| Set up a status line | `/statusline <what to show>` |

### Golden rules

- ✅ Keep **CLAUDE.md** updated with git conventions (and tell the bot to follow it).
- ✅ **Plan first**, implement second.
- ✅ **Test manually**, then let Claude commit, push and open the PR.
- ✅ Humans (or a lead) **review and merge**.
- ✅ Use a **public repo** to run Actions without a paid GitHub plan.
- ✅ Elevate **permissions to write** and pass `github_token` so the bot can comment back.

---

## 13. Screenshots to Capture

> [!todo]
> - ![[gh-auth-status.png]]: successful `gh auth status`
> - ![[plugins-discover-commit-commands.png]]: plugin install screen
> - ![[plan-mode-cookie-policy.png]]: Claude's plan for Issue #2
> - ![[worktrees-folder.png]]: `.claude/worktrees` contents
> - ![[claude-bot-progress-comment.png]]: `@claude` progress comment
> - ![[auto-code-review-comment.png]]: automated PR review
> - ![[statusline-final.png]]: your finished status line

---

## 14. Self-Quiz

1. Name the three ways Claude Code integrates with GitHub.
2. What makes a worktree different from a normal branch?
3. Which two workflow files does `/install-github-app` create, and what triggers each?
4. Which three changes let the review workflow **comment back** on a PR?
5. Why tell Claude "do not commit, push or open a PR" during the fix step?
6. How does Claude Code pass data to a status line script, and how does the script respond?

<details>
<summary>Answers</summary>

1. Terminal, GitHub Actions (`@claude` bot), headless mode (`-p`).
2. A worktree creates a **separate working folder** (plus branch) sharing history and remote, so sessions do not clash.
3. `claude.yml` (an `@claude` mention in issues, PRs or reviews) and `claude-code-review.yml` (PR opened, synchronized, ready for review, reopened).
4. Pass `github_token`, set `track_progress: true`, raise PR and issue permissions to write.
5. So you can **test manually first** and avoid pushing an unverified fix.
6. JSON over **stdin**; the script prints text to **stdout**.

</details>

---

## 15. Practice Exercises

- [ ] Run `gh auth status`, then ask Claude to `git init`, create a public repo and push.
- [ ] Add a git section to your `CLAUDE.md` (branch names, commit prefixes).
- [ ] Install `commit-commands` and ship a docs change with `/commit-push-pr`.
- [ ] Create an issue, plan the fix in plan mode, then implement, test, PR and merge.
- [ ] Open two worktree sessions for two issues and review each PR with Claude.
- [ ] Run `/install-github-app`, merge the workflows, add write permissions, then tag `@claude` on a new issue.
- [ ] Build a status line showing model, git branch, context % and duration.

---

## Related Notes

- [[Claude Code Basics]]
- [[Plan Mode]]
- [[CLAUDE.md]]
- [[Subagents]]
- [[Plugins and Marketplaces]]
- [[GitHub Actions]]
- [[Headless Mode]]
