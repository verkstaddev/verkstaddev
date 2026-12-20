## 3. Berth — parallel coding agents in git worktrees

Repo: https://github.com/verkstaddev/berth

**Show HN title (71 chars):**

```
Show HN: Berth – run a fleet of coding agents in parallel git worktrees
```

**Show HN first comment:**

```
Hey HN, I'm Auzzy. Berth is a local-first workspace for running several CLI
coding agents at once. Each workspace gets its own git worktree and its own
berth/<id> branch, so agents can edit the same repo without stepping on each
other.

One local server owns the state (SQLite via node:sqlite). The browser UI,
installable phone PWA, Tauri desktop shell and CLI are all clients of that
server. You run Claude Code, Codex or any command with your own logins; Berth
never proxies model calls or asks for API keys. You get chat and a raw terminal
for the same session, per-file diff review with line notes that go back to the
agent, keep-and-merge or drop, a coordinator that plans workers, signed
Slack/Linear/GitHub webhooks, cron schedules and an orchestration report.

The hard parts: worktree path guards (canonical path, registered with git, no
symlink escapes), merging cleanly and aborting on conflicts instead of leaving
a half-merged tree, shell-quoting task text so it never becomes a command,
follow-ups to a process that may have already exited, and webhook signature
checks before any work starts. Usage numbers only show when the agent actually
prints them; otherwise it says Unknown.

Limits: single user, no accounts or roles; no PTY, so vim and htop don't work
in the terminal pane; notifications are foreground only; the desktop shell is
checked in CI but not shipped as a signed installer.

Feedback I'd like: what would you need before running this on a real repo with
three agents going at once? Which agent CLIs should be first-class?

MIT, 442 Vitest tests, 16 Playwright tests, CI green.
```

**Reddit — r/selfhosted**

Title:

```
Berth – self-hosted workspace to run several coding agents at once in separate git worktrees
```

Body:

```
Hey r/selfhosted, I'm Auzzy. I built Berth because running two coding agents on
one repo always ended with them fighting over the same files.

Berth runs one local server (Node 24, SQLite built in, data in ~/.berth). Each
workspace gets its own git worktree and berth/<id> branch. You run Claude Code,
Codex or any CLI command with your own logins, watch chat and terminal output
live, review the diff, leave line notes, then keep-and-merge or drop. There is
a browser UI, a phone PWA, a CLI, an optional desktop shell, webhook bots,
cron schedules and a small GitHub/Linear panel.

Security defaults I care about: loopback bind by default, refuses non-loopback
without BERTH_TOKEN, timing-safe bearer auth, no wildcard CORS, signed webhook
checks, worktree path guards, tokens stripped from agent environments. Details
are in SECURITY.md.

Repo: https://github.com/verkstaddev/berth

Honest limits: single user (no accounts or roles), no PTY so full-screen
terminal apps don't work in the pane, and notifications are foreground only.

Setup is `pnpm install && pnpm build && pnpm start`, then open
http://127.0.0.1:4317. There is a fake demo agent so you can try it with no
model at all.

I'd love a security-minded read of SECURITY.md and to hear what you'd need to
run it on your own server. MIT, 442 unit tests, 16 Playwright tests.
```

**X (under 280 chars):**

```
built Berth: one local server gives every coding agent its own git worktree + branch. chat, terminal, diff review, line notes back to the agent, keep&merge or drop. browser, phone PWA, CLI. uses your own logins, no model keys. MIT.
https://github.com/verkstaddev/berth
```

**LinkedIn:**

```
If you run two coding agents on the same repo, they will edit the same files
and make a mess. I built Berth to fix that.

Berth is a local-first workspace that gives every agent its own git worktree
and branch. It runs Claude Code, Codex or any command with your own logins. You
watch chat and terminal output, review the diff, send line notes back to the
agent, then keep-and-merge or drop. It works in a browser, on your phone as a
PWA, or from the CLI.

One local server owns the state in SQLite. Loopback by default, bearer token
for remote, signed webhooks, path guards on worktrees.

Repo (MIT, 442 unit tests): https://github.com/verkstaddev/berth

If you already run agents in parallel, what is missing for you?

— Auzzy
```
