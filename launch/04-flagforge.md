## 4. FlagForge — feature flags, RBAC and audit in one Go binary

Repo: https://github.com/auzzybuilds/flagforge

**Show HN title (70 chars):**

```
Show HN: FlagForge – feature flags, RBAC and audit log in one Go binary
```

**Show HN first comment:**

```
Hey HN, I'm Auzzy. I wanted a small self-hosted feature-flag service with no
external dependencies and a real audit trail, so I built FlagForge.

It is one Go binary: HTTP API, JSON snapshot store (atomic temp+rename, mode
0600), session and SDK-key auth, admin/editor/viewer roles, server-sent events
so open dashboards update live, Prometheus metrics, and a vanilla-JS dashboard
embedded in the binary. No external fonts, scripts or CDNs.

Flags have an enabled switch, 0–100% rollout, and per-user allow/deny
overrides. Bucketing is deterministic: FNV-1a(flagKey + ":" + userKey) % 10000,
so the same user lands in the same bucket across restarts and servers. Explicit
deny wins over allow; that is documented and tested.

The hard parts: getting the RBAC matrix and 401-vs-403 right on every endpoint,
keeping slow SSE clients from blocking writes, making persistence atomic, and
testing the distribution across 20,000 users per rollout percentage.

Measured on a 2-core cloud VM (repro commands in docs/BENCHMARKS.md): 15,321
eval requests/s over loopback, p95 3.3 ms. Treat that as indicative, not a
capacity promise.

Limits: single node, one workspace, JSON file storage, no replication, boolean
flags only, no scheduling or experiments, no MFA or password reset. PBKDF2
because the standard library has no memory-hard KDF and I wanted zero deps.

Feedback I'd like: what would stop you from self-hosting this for real? What
audit or RBAC detail do you need before it passes review?

MIT, 45 test functions under -race, CI runs vet, tests, build, Docker smoke test.
```

**Reddit — r/devops**

Title:

```
Self-hosted feature flags in one Go binary with RBAC and an audit log – what would you need to run it?
```

Body:

```
Hey r/devops, I'm Auzzy. I built a small self-hosted feature-flag service
called FlagForge and I'm looking for ops feedback before I call it done.

What it is: one Go binary. Embedded dashboard, HTTP API, JSON snapshot file
(atomic writes, 0600), session cookie auth plus revocable SDK keys stored as
SHA-256 hashes, admin/editor/viewer roles, an audit log with actor/action/target
and time, SSE live updates, Prometheus metrics, health/ready endpoints, request
IDs and security headers. Deterministic percentage rollout and per-user
allow/deny overrides.

Repo: https://github.com/auzzybuilds/flagforge

Measured on a 2-core VM over loopback: ~15.3k eval requests/s, p95 3.3 ms.
Raw output and commands are in docs/BENCHMARKS.md.

Honest gaps: single node, one workspace, no replication, JSON file storage
instead of a database, boolean flags only, no scheduled changes or experiments,
no MFA, no password reset, no SSO. This is not a LaunchDarkly replacement; it
is the small thing for when you do not want a SaaS dependency.

I'd like to hear from people running flags in production: what would block
you from self-hosting this? Is a single audit log enough for your reviews, or
do you need export to your SIEM? Would a Postgres backend change your mind?
```

**X (under 280 chars):**

```
built FlagForge: self-hosted feature flags in one Go binary. deterministic % rollout, allow/deny overrides, RBAC, hashed SDK keys, audit log, SSE live dashboard, Prometheus metrics. ~15.3k evals/s on a 2-core VM. MIT.
https://github.com/auzzybuilds/flagforge
```

**LinkedIn:**

```
Not every project needs a feature-flag SaaS. Sometimes you just want a small
binary with an audit trail.

FlagForge is a self-hosted feature-flag service in one Go binary. You get
deterministic percentage rollouts, per-user allow/deny overrides, admin/editor/
viewer roles, revocable SDK keys stored hashed, an audit log of every change,
live dashboard updates over server-sent events, and Prometheus metrics. The
data lives in one JSON file with atomic writes.

Repo (MIT, 45 test functions under the race detector):
https://github.com/auzzybuilds/flagforge

It is single-node and honest about it: no replication, boolean flags only, no
MFA or SSO yet. I'd like to hear from engineers who run flags in production:
what would you need before self-hosting this?

— Auzzy
```
