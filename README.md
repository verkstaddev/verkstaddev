# Auzzy

**Security-focused software engineer: detection tooling, DevSecOps CLIs and backend systems.** I build defensive security tools with public code, tests, CI and measured results, plus the backend systems underneath them. Go, Python, TypeScript.

[Portfolio](https://auzzybuilds.github.io/auzzy-portfolio/) · [GitHub](https://github.com/auzzybuilds) · [Email](mailto:auzzybuilds@gmail.com)

[![README links](https://github.com/auzzybuilds/auzzybuilds/actions/workflows/ci.yml/badge.svg)](https://github.com/auzzybuilds/auzzybuilds/actions/workflows/ci.yml)

## Security engineering

- **[LeakGuard](https://github.com/auzzybuilds/leakguard)** - Secret scanner CLI in Go for source trees and git history: 11 detectors (AWS, GitHub, Slack, Stripe, Google, private keys, JWTs, generic high-entropy), Shannon entropy gates, fingerprinted baselines that survive moves, redacted evidence, text/JSON/SARIF 2.1.0 output and a GitHub Action. 44 test functions under `-race`; 22.2 MB/s on a 10 MB corpus; 0 findings on its own repository.
- **[SkillGuard](https://github.com/auzzybuilds/skillguard)** - Self-hosted registry, verifier, trust scanner and sandboxed runner for AI agent skills, in Go: Ed25519 manifest signing, tamper detection, prompt-injection and hidden-Unicode scanning, per-project policy gates, Linux namespace sandbox with seccomp and an allowlist network broker, append-only audit log and an embedded dashboard. 155 tests; CI passes.
- **[LogHound](https://github.com/auzzybuilds/loghound)** - Offline blue-team triage for SSH auth logs and web access logs, in Python: 11 detection rules mapped to MITRE ATT&CK (brute force T1110, spraying T1110.003, successful login after failures T1078, invalid-user enumeration T1087, SQLi and path traversal T1190, XSS T1059.007, scanner User-Agents T1595.002, sensitive-file probes T1083, directory enumeration T1595.003, exposed sensitive path T1552.001), per-IP risk ranking, defanged IOCs and text/JSON/Markdown reports. 70 tests; bundled incident: 53 events -> 12 findings (2 critical, 5 high, 5 medium), all 11 rules fired.
- **[WebSentry](https://github.com/auzzybuilds/websentry)** - Passive HTTP security posture scanner in Python: 21 checks across transport/TLS, security headers, cookie flags and HTML mixed content, weighted A-F grading with caps for missing or untrusted HTTPS, and one concrete fix per finding. 78 tests; the demo weak site grades F (50/100) with 11 findings.
- **[PortScope](https://github.com/auzzybuilds/portscope)** - Concurrent TCP port scanner and service fingerprinter in Go for authorized testing: worker pool, banner grabbing, HTTP/TLS/Redis probes, TLS certificate inspection (CN, expiry, version), risk notes and JSON output. 30 tests under `-race`; localhost 1-1024 scan in 19 ms across three runs.

## Selected engineering projects

- **[RaftKV](https://github.com/auzzybuilds/raftkv)** - Raft-replicated key-value store in Go: leader election, log replication, snapshots, linearizable reads and a three-node HTTP API. 29 race-tested functions; 1,055.5 PUT/s at 16 workers; 419 ms leader failover.
- **[Mica](https://github.com/auzzybuilds/mica)** - Scripting language built from scratch in Go: lexer, parser, bytecode compiler, stack VM, REPL and a sandboxed browser playground. 94 tests; `fib(25)` in 80.9 ms.
- **[VecLite](https://github.com/auzzybuilds/veclite)** - Embeddable HNSW vector search engine in Go: metadata filters, atomic snapshots and a REST API. 10k x 64d: recall@10 0.9225 at efSearch 64 (2,730 QPS), 0.9840 at efSearch 128 (1,681 QPS).
- **[FlagForge](https://github.com/auzzybuilds/flagforge)** - Feature-flag and audit service in Go: RBAC, hashed SDK keys, deterministic rollout, SSE updates and an embedded dashboard. 45 tests; 15,321 eval requests/s; p95 3.3 ms.
- **[Trellis](https://github.com/auzzybuilds/trellis)** - Personal coding and assistant agent in Go: provider-neutral agent loop, approval policy, self-written skills, SQLite memory with FTS5, Telegram/Discord/webhook gateways and an MCP client. 362 tests under `-race`; 6/6 eval scenarios.
- **[Berth](https://github.com/auzzybuilds/berth)** - Local-first workspace for running coding agents in parallel git worktrees: chat, terminal, diff review, signed Slack/Linear/GitHub webhooks, plugins and a mobile PWA. 442 Vitest tests; 16 Playwright tests.
- **[Catalogd](https://github.com/auzzybuilds/catalogd)** - Self-hosted data and AI asset catalog in one Go binary: versioned assets, column-level SQL lineage, ranked search, RBAC grants, quality checks and an embedded dashboard. 120 tests.
- **[Shortlink API](https://github.com/auzzybuilds/shortlink-api)** - FastAPI + PostgreSQL URL shortener with Argon2id passwords, hashed bearer tokens, rate limits, security headers and migrations. 41 tests; 292.3 redirect req/s at 40 concurrent users with 0 failures across 3,300 requests.
- **[PocketKV](https://github.com/auzzybuilds/pocketkv)** - Redis-style RESP server in Go: 64 shards, TTL, AOF with fsync policies, CRC32 snapshots and SCAN. 41 tests under `-race`; 936,506 pipelined GET/s.
- **[ReelForge](https://github.com/auzzybuilds/reelforge)** - Code-first video rendering in TypeScript: typed scene definitions to H.264 MP4 through headless Chromium and ffmpeg, with a job queue and live WebSocket progress. 241 tests.

## Skills

**Security:** secret scanning with regex + Shannon entropy, SARIF 2.1.0, Ed25519 manifest signing and verification, prompt-injection and Unicode threat scanning, Linux namespaces + seccomp sandboxing, policy enforcement, MITRE ATT&CK mapping, blue-team log triage, security headers (CSP, HSTS, cookie flags), TLS inspection, authorized network scanning, RBAC and audit logging.  
**Languages:** Go, Python, TypeScript, JavaScript, SQL, Lua  
**Systems and backend:** Raft, HNSW, bytecode VMs, RESP2, REST APIs, Server-Sent Events, WebSockets, FastAPI, Node.js, Express, PostgreSQL, SQLite, Redis, Docker, GitHub Actions  
**Data:** DuckDB, dbt, PySpark, pandas, scikit-learn, Prefect  
**Frontend:** React, Next.js, Tailwind CSS, Three.js

## How I work

Every project ships with automated tests, CI, a README with a design note where relevant, measured results you can reproduce and a list of limitations.

## Contact

- **Email:** [auzzybuilds@gmail.com](mailto:auzzybuilds@gmail.com)
- **GitHub:** [github.com/auzzybuilds](https://github.com/auzzybuilds)
- **Portfolio:** [auzzybuilds.github.io/auzzy-portfolio](https://auzzybuilds.github.io/auzzy-portfolio/)
