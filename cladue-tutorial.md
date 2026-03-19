# Claude Code - Tutorial for New Users

A practical guide to getting the most out of Claude Code for everyday development work.

---

## Table of Contents

1. [Setup & Connections](#setup--connections)
2. [Essential Basics](#essential-basics)
3. [Working with GitHub](#working-with-github)
4. [Working with Jira (Atlassian)](#working-with-jira-atlassian)
4. [Working with Confluence](#working-with-confluence)
5. [Code & File Operations](#code--file-operations)
6. [Slash Commands](#slash-commands)
7. [Agents & Parallel Work](#agents--parallel-work)
8. [Memory System](#memory-system)
9. [Pro Tips & Tricks](#pro-tips--tricks)

---

## Setup & Connections

### Git / GitHub

Claude Code uses your local Git and GitHub CLI (`gh`) — no extra config needed if they already work.

| Step | Command |
|---|---|
| Install GitHub CLI | `winget install GitHub.cli` or download from github.com/cli/cli |
| Authenticate | `gh auth login` (follow the prompts, choose HTTPS) |
| Verify | `gh auth status` — should show your username |
| Clone a repo | `gh repo clone org/repo` or `git clone <url>` |

Once `gh` is authenticated, Claude Code can create PRs, review code, check CI, and more — automatically.

> **Tip:** Run Claude Code from inside a Git repo directory so it has full context.

### Jira / Atlassian

Jira access is provided through the Atlassian MCP (Model Context Protocol) integration.

| Step | Details |
|---|---|
| Enable the integration | In Claude Code settings, enable the Atlassian MCP server |
| Authenticate | Follow the OAuth prompt — it will open your browser to authorize access to your Atlassian account |
| Verify | Ask Claude: `"list available Jira projects"` — if it returns results, you're connected |

Once connected, Claude Code can read/create/update Jira issues, search with JQL, manage Confluence pages, and more.

> **Note:** You need access to the Jira/Confluence instance through your Atlassian account. Claude Code uses your permissions.

---

## Essential Basics

### Starting a Conversation
- Just type what you need. Be specific and direct.
- Claude Code works best when you give it context: file paths, error messages, ticket IDs.

### Navigation
- `/help` — Get help with Claude Code features
- `/clear` — Clear conversation context
- `/compact` — Compress conversation to save context window
- `/fast` — Toggle fast mode (same model, faster output)

---

## Working with GitHub

### Pull Requests

| What you want | What to say |
|---|---|
| Create a PR | `create a PR for this branch` |
| Review a PR | `review PR #123` or paste the PR URL |
| View PR comments | `show comments on PR #123` |
| Check CI status | `check the status of PR #123` |
| List open PRs | `list open PRs` or `list my PRs` |

### Common GitHub Workflows

```text
# Fix a bug from an issue
"Look at issue #45, fix the bug, and create a PR"

# Review someone's work
"Review PR #123 and summarize the changes"

# Check what's failing
"Why is the CI failing on PR #88?"

# Compare branches
"What changed between main and feature/new-auth?"
```

### Git Operations

| What you want | What to say |
|---|---|
| See recent changes | `show me recent commits` |
| Create a commit | `commit these changes` (Claude follows your repo's style) |
| Create a branch | `create a branch called feature/xyz` |
| See diff | `show me what changed` |
| Blame a line | `who last changed line 42 in src/app.ts?` |

> **Important:** Claude Code will never commit or push unless you explicitly ask.

---

## Working with Jira (Atlassian)

Claude Code has full Jira integration via the Atlassian MCP tools.

### Reading Issues

| What you want | What to say |
|---|---|
| Get issue details | `get Jira issue PROJ-123` |
| Search issues | `search Jira for open bugs assigned to me in project PROJ` |
| List projects | `show me available Jira projects` |
| Check transitions | `what transitions are available for PROJ-123?` |

### Modifying Issues

| What you want | What to say |
|---|---|
| Create an issue | `create a Jira bug in PROJ: "Login fails on mobile"` |
| Add a comment | `add a comment to PROJ-123: "Fixed in PR #45"` |
| Transition an issue | `move PROJ-123 to In Review` |
| Edit fields | `update PROJ-123 summary to "Updated title"` |
| Log work | `log 2 hours on PROJ-123` |
| Link issues | `link PROJ-123 blocks PROJ-456` |

### Power Workflows (Jira + GitHub)

```text
# End-to-end ticket workflow
"Look at PROJ-123, fix the issue described, commit, create a PR,
 and add a comment on the Jira ticket with the PR link"

# Triage
"Search Jira for unassigned bugs in PROJ created this week and summarize them"

# Status update
"Find all Jira issues assigned to me that are In Progress
 and check if any have open PRs"
```

### JQL Search Tips

You can use JQL (Jira Query Language) directly:

```text
"Search Jira with JQL: project = PROJ AND status = 'In Progress' AND assignee = currentUser()"

"Search Jira with JQL: project = PROJ AND created >= -7d ORDER BY priority DESC"
```

---

## Working with Confluence

| What you want | What to say |
|---|---|
| Read a page | `get Confluence page with ID 12345` or search by title |
| Search pages | `search Confluence for "deployment guide"` |
| Create a page | `create a Confluence page in space DEV titled "Runbook"` |
| Update a page | `update Confluence page 12345 with new content` |
| Add a comment | `add a comment on Confluence page 12345` |
| List spaces | `list Confluence spaces` |

---

## Code & File Operations

### Reading & Searching

```text
# Read a specific file
"Read src/auth/login.ts"

# Search for a pattern across the codebase
"Find all files that import AuthService"

# Find files by name
"Find all *.test.ts files in src/"

# Explore the codebase
"How does the authentication flow work in this project?"
```

### Editing Code

```text
# Targeted edit
"In src/utils.ts, rename the function `getData` to `fetchUserData`"

# Bug fix
"The function at src/api.ts:45 throws when input is null. Fix it."

# Add a feature
"Add a retry mechanism to the HTTP client in src/http.ts"

# Refactor
"Extract the validation logic in src/form.ts into a separate function"
```

### Running Commands

```text
# Run tests
"Run the test suite"

# Build the project
"Run the build and tell me if there are errors"

# Install dependencies
"Install axios as a dependency"
```

---

## Pasting Images & Screenshots

Claude Code is multimodal — it can see and analyze images you share.

| What you want | How to do it |
|---|---|
| Paste a screenshot | Copy image to clipboard, then paste directly into the CLI |
| Share a file path | `"Look at this screenshot: /tmp/error.png"` |
| UI bug | Paste screenshot + `"What's wrong with this UI?"` |
| Error screenshot | Paste screenshot + `"Fix this error"` |
| Design reference | Paste mockup + `"Implement this layout"` |

### Use Cases
- **Debug from screenshots** — paste an error dialog or stack trace image
- **UI review** — paste a screenshot and ask Claude to spot issues or match a design
- **Diagram understanding** — paste architecture diagrams or flowcharts for context
- **Terminal output** — screenshot long terminal output instead of copying text

> **Tip:** Pasting an image is often faster than describing a problem. If you see it, paste it.

---

## Slash Commands

| Command | What it does |
|---|---|
| `/help` | Show help and available commands |
| `/clear` | Clear conversation history |
| `/compact` | Compress context to free up space |
| `/fast` | Toggle fast output mode |
| `/commit` | Create a commit with a good message |
| `/review-pr` | Review a pull request |

---

## Agents & Parallel Work

Claude Code can spawn sub-agents to handle complex tasks in parallel.

```text
# Research multiple things at once
"Look up how auth works AND how the database schema is structured"

# Run tasks in parallel
"Run the tests and lint the code in parallel"

# Deep exploration
"Do a thorough exploration of how error handling works across the codebase"
```

---

## Memory System

Claude Code remembers things across conversations.

```text
# Save a preference
"Remember that I prefer small, focused PRs"

# Save context
"Remember that the PAYMENTS project in Jira tracks billing bugs"

# Recall
"What do you remember about my preferences?"

# Forget
"Forget what you know about my testing preferences"
```

---

## Pro Tips & Tricks

### 1. Be Specific, Not Vague
- **Bad:** `fix the bug`
- **Good:** `fix the null pointer in src/api.ts:32 when user.email is undefined`

### 2. Give Context with URLs or IDs
- Paste GitHub PR URLs, Jira ticket IDs, or file paths directly.
- `"Look at https://github.com/org/repo/pull/42"` works great.

### 3. Chain Tasks
- You can ask Claude to do multi-step workflows in one request:
  `"Read PROJ-123, implement the fix, write tests, and create a PR"`

### 4. Use Claude for Code Review
- `"Review the changes in this branch for security issues"`
- `"Check if there are any performance concerns in the diff"`

### 5. Ask for Explanations
- `"Explain what src/middleware/auth.ts does, I'm new to this codebase"`
- `"Why does this test fail?"` (paste the error)

### 6. Let Claude Explore
- For unfamiliar codebases: `"Give me an overview of this project's architecture"`
- `"What dependencies does this project use?"`

### 7. Iterate, Don't Over-Specify
- Start simple, refine as you go. Claude keeps context within the conversation.

### 8. Use Plans for Big Tasks
- For complex work: `"Let's plan how to implement feature X before coding"`
- Claude will outline steps and get your approval before executing.

### 9. Scope Your Requests
- Claude works best with focused tasks. Break large projects into pieces.

### 10. Trust But Verify
- Always review generated code before committing.
- Ask Claude to run tests after making changes.

---

## Quick Reference Card

| Task | Command / Prompt |
|---|---|
| Fix a bug | `fix the error in <file>:<line>` |
| Create a PR | `create a PR` |
| Review a PR | `review PR #N` |
| Get Jira ticket | `get Jira issue KEY-123` |
| Search Jira | `search Jira for <query>` |
| Move ticket | `transition KEY-123 to Done` |
| Commit changes | `commit these changes` |
| Run tests | `run tests` |
| Explore code | `how does <feature> work?` |
| Remember something | `remember that <fact>` |

---

*Generated for Claude Code users. Keep this file handy as a cheat sheet!*
 
