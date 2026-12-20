## 2. Trellis — personal coding agent in Go that grows its own skills

Repo: https://github.com/auzzybuilds/trellis

**Show HN title (74 chars):**

```
Show HN: Trellis – a Go coding agent that drafts and reuses its own skills
```

**Show HN first comment:**

```
Hey HN, I'm Auzzy. Trellis is a personal coding and assistant agent in one Go
binary. It talks to any OpenAI-compatible chat completions endpoint (cloud or
local), runs tools in a loop, and keeps notes about you.

The part I care about is the learning loop. After a task that took real work,
it drafts a SKILL.md file (name, keywords, steps) into a drafts folder. You
accept, edit or reject it. Accepted skills get matched by keyword on later
tasks and injected into the prompt. When a run fails or you correct it, the
skill gets a versioned Troubleshooting or Corrections note. Nothing is
auto-accepted unless you turn that on.

Also in the binary: raw-mode TUI, SQLite memory with FTS5 mirrored to Markdown,
cron schedules, subagents, an MCP client, local/Docker/SSH shell backends, and
a gateway so you can talk to it on Telegram, Discord or a signed webhook.

The hard parts were mostly safety and honesty: an allow/ask/deny command policy
that splits shell lines on operators so an allowed `ls` cannot approve
`ls; rm -rf ~`, a workspace sandbox with symlink resolution, secret redaction
in logs and stored tool output, and keeping evals deterministic with a mock
provider so they prove the loop and not the model.

Limits worth knowing: skill matching is simple keyword matching, not embeddings;
the model decides whether a draft is useful, so weak models write weak skills;
single process, single user.

Feedback I'd like: is a self-written, human-reviewed skill file actually
useful to you, or does it become noise? What would you want it to learn first?

MIT, 362 tests under -race, CI on Linux/macOS/Windows.
```

**Reddit — r/LocalLLaMA**

Title:

```
Built a Go coding agent that writes its own reusable skills, works with any OpenAI-compatible endpoint (local too)
```

Body:

```
Hey r/LocalLLaMA, I'm Auzzy. I built Trellis, a personal coding agent in one Go
binary. Point it at any OpenAI-compatible /v1/chat/completions endpoint: a
cloud API or your own local server. No changes needed, just base_url + model.

What makes it different: after a task that took several tool calls, it drafts a
SKILL.md file for itself. You review it (accept, edit or reject). Later runs
match that skill by keyword and reuse it. If a run fails or you correct it, the
skill gets a versioned note.

It also has SQLite memory + Markdown mirrors, cron jobs, subagents, an MCP
client, and a Telegram/Discord/signed-webhook gateway. `trellis eval` runs
offline with a mock provider, and `trellis chat` works offline too, so you can
try the whole loop without a key.

Repo: https://github.com/auzzybuilds/trellis

Honest limits: skill matching is keyword based, not embeddings; the skills are
only as good as the model that writes them; and the recorded evals prove the
loop and tool use, not model quality.

I'd really like to know: which local models are you running with tool calling
today, and does a "draft a skill, review it, reuse it" loop help you? What
would you want it to remember or learn first?
```

**X (under 280 chars):**

```
built Trellis: one Go binary coding agent. after a hard task it drafts a SKILL.md, you accept/edit it, and reuses it next time. any OpenAI-compatible endpoint incl. local. memory, cron, MCP, Telegram/Discord. MIT, 362 tests.
https://github.com/auzzybuilds/trellis
```

**LinkedIn:**

```
Most coding agents start from zero on every task. I wanted one that keeps what
it learned.

Trellis is a personal coding agent I built in Go. After a task that took real
work, it drafts a skill file for itself. You review it, accept or edit it, and
on later tasks it matches and reuses that skill. When you correct it, the skill
gets a versioned note.

It runs on any OpenAI-compatible endpoint, keeps memory in SQLite plus
Markdown, and can reach you on Telegram or Discord. One Go binary, MIT license,
362 tests under the race detector.

Repo: https://github.com/auzzybuilds/trellis

I'm curious what builders think: should an agent write its own playbooks, or
should those stay hand-written?

— Auzzy
```
