# Claude Code Agent View: One Screen For Every Background Session

![Claude Code Agent View](images/img1-hero.jpeg)

Anthropic shipped **Agent View** in Claude Code `v2.1.139`. One command, `claude agents`, and you get a dashboard of every Claude Code session running on your machine.

It is in research preview. It is also the most consequential UX change to Claude Code since subagents.

***Dispatch many. Watch state. Step in only when needed.***

## What It Actually Is

![Agent View dashboard](images/img2.jpeg)

A terminal dashboard for **background Claude Code sessions**.

Each row is a full Claude Code conversation that keeps running with no terminal attached. You can close the window, close your shell, start a new session — the dispatched work keeps going.

The work is hosted by a per-user **supervisor process** that sits separately from your terminal. Background sessions are detached child processes the supervisor manages.

***This is harness, not model. And harness is where the gains are now.***

## A Quick Note On Naming

Anthropic uses two names for the same thing.

- **Agent View** is the product name — the dashboard UI.
- **`claude agents`** is the shell command that opens it.

When someone says *Claude agents* in this context, they almost always mean Agent View.

***Do not confuse this with subagents.***

Subagents are an older, separate feature — custom agents defined in frontmatter, managed with `/agents` *inside* a session. They are sub-conversations spawned **inside** a single Claude Code session.

Agent View is the dashboard **across** sessions.

![Agent View vs subagents](images/img3.png)

| Name | What it is | How you invoke it |
|---|---|---|
| Agent View | Dashboard for background sessions | `claude agents` (shell) |
| Subagents | Sub-conversations inside one session | `/agents` (inside a session) |

Same word, two layers. Worth being precise.

## Why It Matters

![Why Agent View matters](images/img4.png)

For months the answer to "run agents in parallel" has been: open more terminals, juggle tmux panes, lose track of which session is blocked on what.

Agent View collapses that into a single grouped list:

- **Ready for review** — sessions that opened a PR
- **Needs input** — sessions waiting on a question
- **Working** — sessions actively running tools
- **Completed** — finished, failed, or stopped

A status dot on the right of each row mirrors the PR check state. Green dot, you merge. Yellow dot, you look.

***You stop reading transcripts. You start triaging rows.***

## The Mental Model

Three things to internalise:

**1. Background sessions are not terminal-bound.** A session does not die when you close your terminal. The supervisor owns it.

**2. Edits are isolated by worktree.** Before writing files, a background session moves itself into `.claude/worktrees/<id>/`. Parallel sessions read the same checkout but write to their own. No more "two agents fighting over the same file."

**3. Sessions are local.** They do not survive sleep or shutdown. Wake the machine and run `claude respawn --all`.

## Practical Walk-Through

Try this end-to-end. Five minutes.

### Step 1 — Open Agent View

```bash
claude agents
```

![Empty Agent View dashboard](images/img5.png)

You land on an empty dashboard. Header shows your Claude Code version, current model, working directory, and a session counter.

### Step 2 — Dispatch Three Sessions In Parallel

At the input at the bottom, type a task and hit `Enter`. Then immediately type another. Then a third.

Examples:

```
audit this repo for hard-coded API keys and write findings to SECURITY.md
```

```
read README.md and rewrite the Quickstart section to be more concise
```

```
list every TODO and FIXME comment grouped by file
```

![Three parallel sessions](images/img6.png)

Three rows appear. Each becomes its own background process with its own worktree.

***Each prompt is a new session. Not a follow-up to the previous one.***

![Parallel sessions in action](images/img7.gif)

### Step 3 — Peek Without Attaching

![Peek panel](images/img8.png)

Arrow-key to a row, press `Space`. A peek panel shows the most recent output or the question the session is blocked on.

When the session is asking a multiple-choice question, hit a number key to answer. When it is blocked on something else, hit `Tab` for a suggested reply.

You can reply, send a Bash command (prefix with `!`), or move to the next session — all without leaving the dashboard.

### Step 4 — Attach For Full Conversation

`Enter` or `→` on a row attaches. The terminal becomes that session, exactly as if you had run `claude` in its working directory.

`←` on an empty prompt detaches you back to the dashboard. The session keeps running.

### Step 5 — From The Shell

You do not need to be inside Agent View to dispatch:

```bash
claude --bg "investigate the flaky SettingsChangeDetector test"
```

Run a specific subagent as the main agent:

```bash
claude --agent code-reviewer --bg "review the diff on this branch"
```

Background an existing session from inside it:

```
/bg run the test suite and fix any failures
```

***Three entry points. Same supervisor. Same dashboard.***

## Keyboard Shortcuts Worth Memorising

| Key | Action |
|---|---|
| `Space` | Peek at the selected session |
| `Enter` / `→` | Attach to selected session |
| `Shift+Enter` | Dispatch and attach in one step |
| `Ctrl+S` | Group by directory instead of state |
| `Ctrl+T` | Pin a session to the top |
| `Ctrl+X` | Stop session (twice within 2s to delete) |
| `←` (empty prompt) | Detach back to dashboard |
| `?` | Show all shortcuts |

## What This Replaces

For solo developers, this replaces tmux discipline for running parallel Claude sessions.

For teams, the interesting comparison is with **Claude Code on the web** — which gives you the same parallel-session pattern but in a managed cloud environment instead of your laptop. Agent View is local-first. Web is cloud-first. Same mental model.

The third comparison is **agent teams** — multiple sessions that explicitly message each other. Agent View does not coordinate sessions; it just lists them. Coordination is still your job.

## Honest Limitations

- **Quota multiplies.** Ten parallel sessions burn quota ten times faster.
- **Local only.** Laptop sleeps, sessions stop. `claude respawn --all` to restart.
- **Worktrees evaporate on delete.** Push or commit before pressing `Ctrl+X` twice.
- **Row summaries cost a Haiku call** every ~15 seconds while a session is working.

## The Implication

The unit of work in Claude Code is shifting.

For a year the unit was *the session* — one terminal, one conversation, your full attention. Agent View makes the unit *the task*: dispatch it, let the supervisor run it, look in when a dot turns yellow.

***The model writes the code. The harness decides whether ten of them can run at once without you losing the plot.***

Agent View is the harness catching up.

---

**Author:** Cobus Greyling
