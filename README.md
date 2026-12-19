# Auzzy

**Software engineer — backend systems, distributed systems, developer tools and data pipelines.** I build small systems with public code, tests, CI and measured results. Go, Python, TypeScript.

[Portfolio](https://auzzybuilds.github.io/auzzy-portfolio/) · [GitHub](https://github.com/auzzybuilds) · [Email](mailto:auzzybuilds@gmail.com)

[![README links](https://github.com/auzzybuilds/auzzybuilds/actions/workflows/ci.yml/badge.svg)](https://github.com/auzzybuilds/auzzybuilds/actions/workflows/ci.yml)

## Flagship systems

Each system has automated tests, CI, Docker or one-command setup, a design note and numbers you can reproduce.

- **[RaftKV](https://github.com/auzzybuilds/raftkv)** — Raft-replicated key-value store in Go: leader election, log replication, snapshots, linearizable reads and a three-node HTTP API with a CLI. 29 race-tested functions · 1,055.5 PUT/s at 16 workers · 419 ms leader failover.
- **[Mica](https://github.com/auzzybuilds/mica)** — Scripting language built from scratch: lexer, parser, bytecode compiler, stack VM, REPL and a sandboxed browser playground. 94 test functions · `fib(25)` in 80.9 ms · 2M-step playground limit.
- **[VecLite](https://github.com/auzzybuilds/veclite)** — Embeddable HNSW vector search engine in Go with metadata filters, atomic snapshots and a REST API. 10k × 64d: recall@10 0.9225 at efSearch 64 (2,730 QPS) and 0.9840 at efSearch 128 (1,681 QPS).
- **[FlagForge](https://github.com/auzzybuilds/flagforge)** — Feature-flag and audit service in Go and JavaScript: RBAC, hashed SDK keys, deterministic rollout, SSE updates and an embedded dashboard. 45 test functions · 15,321 eval requests/s · p95 3.3 ms · 0 errors.
- **[LeakGuard](https://github.com/auzzybuilds/leakguard)** — Secret scanner CLI in Go: 11 detectors, entropy checks, git history scanning, baselines and SARIF output. 44 test functions · 22.2 MB/s on a 10 MB corpus · 0 self-findings.
- **[OpsPilot](https://github.com/auzzybuilds/opspilot)** — Multi-tenant support desk with RBAC, webhook ingestion, background triage, SLA clocks and KPI dashboard. Next.js, Prisma and PostgreSQL. [Live demo](https://auzzybuilds.github.io/opspilot/).

## More software

- **[Reelforge](https://github.com/auzzybuilds/reelforge)** — Code-first video rendering in TypeScript: typed scene definitions rendered through headless Chromium and ffmpeg to H.264 MP4, with a job queue, workers, retries, cancellation, live WebSocket progress, SQLite/Postgres storage and a studio page. 241 tests · 7 rendered stills · MIT · CI: typecheck, lint, build, tests and demo.
- **[Trellis](https://github.com/auzzybuilds/trellis)** — Personal coding and assistant agent in Go: provider-neutral agent loop, TUI and run mode, approval policy, a learning loop that writes its own SKILL.md skills, SQLite memory with FTS5 session search, Telegram/Discord/webhook gateways, cron schedules, subagents, local/Docker/SSH backends, an MCP client and a loopback status page. 362 tests under `-race` · 6/6 eval scenarios · MIT · CI: Linux, macOS and Windows builds.
- **[Berth](https://github.com/auzzybuilds/berth)** — Local-first workspace for running a fleet of coding agents in parallel git worktrees: Fastify server, keep/merge/drop, chat and raw terminal in one session, diff review with line notes, commit and PR actions, Slack/Linear/GitHub bots with signed webhooks, plugins and themes, Tauri 2 desktop shell and mobile PWA. 442 Vitest tests · 16 Playwright tests · MIT · CI: tests, Playwright and cargo check.
- **[Shortlink API](https://github.com/auzzybuilds/shortlink-api)** — FastAPI + PostgreSQL short-link service with Argon2id passwords, hashed bearer tokens, rate limits, migrations and security headers. 41 tests · 292.3 redirect req/s at 40 concurrent users · 0 failures across 3,300 requests.
- **[TaskDeck](https://github.com/auzzybuilds/team-taskboard)** — React 19 + Express + SQLite team task board with HttpOnly cookie sessions, scrypt, validation and Docker. 42 tests (28 API, 14 UI) · 177 ms Vite build.
- **[PocketKV](https://github.com/auzzybuilds/pocketkv)** — RESP2 key-value server in Go: 64 shards, TTL, AOF with fsync policies and rewrite, CRC32 snapshots and SCAN. 41 tests under `-race` · 936,506 pipelined GET/s · 74,827 SET/s with AOF `everysec` (pipeline 1).
- **[Ai Chat Service](https://github.com/auzzybuilds/Ai)** — FastAPI chat API with JSON and SSE streaming, multi-turn history, web UI and CLI. Runs in mock mode without a key. [Static demo](https://auzzybuilds.github.io/Ai/).
- **[Jarvis](https://github.com/auzzybuilds/Agent)** — TypeScript multi-agent orchestrator with REST and WebSocket APIs plus an Expo React Native client; runs end to end in mock mode.
- **[Omnqor Technologies](https://github.com/auzzybuilds/omnqor-technologies)** — Next.js 16 + TypeScript company site with a Three.js hero, contact form, signed admin area and Supabase migrations. 15 Vitest tests.
- **[SkillGuard](https://github.com/auzzybuilds/skillguard)** — Registry, verifier, trust scanner and sandboxed runner for AI agent skills in Go: ed25519 signing, prompt-injection and hidden-text scanning, policy checks, Linux namespace sandbox and an embedded dashboard. 155 tests · CI passes.
- **[Catalogd](https://github.com/auzzybuilds/catalogd)** — Self-hosted data and AI asset catalog in one Go binary: versioned assets, column-level SQL lineage, ranked search, RBAC grants, quality checks and an embedded dashboard. 120 tests · MIT · CI passes.

## Data & ML

- **[Support Ops Pipeline](https://github.com/auzzybuilds/support-ops-pipeline)** — Python ETL that normalizes Zendesk, Freshdesk and Intercom exports into a DuckDB warehouse with validation, an analytics API and a static report. [Live report](https://auzzybuilds.github.io/support-ops-pipeline/).
- **[Live Data Pipeline](https://github.com/auzzybuilds/live-data-pipeline)** — Open-Meteo → at-least-once queue → PostgreSQL → FastAPI dashboard. 536 observations across 8 cities, 0 pending, 31.36 ms median latency; 47 tests.
- **[Big Dataset Analysis](https://github.com/auzzybuilds/big-dataset-analysis)** — PySpark over 9.55M NYC yellow taxi rows: 8.46M clean trips in 91 date partitions, six SQL analyses and an offline HTML report; 17 tests.
- **[Data Warehouse](https://github.com/auzzybuilds/data-warehouse)** — DuckDB + dbt ELT on NYC 311 data: 27,502 unique requests, incremental fact table, three marts, 32/32 dbt checks and 10 tests.
- **[Realtime Analytics Dashboard](https://github.com/auzzybuilds/realtime-analytics-dashboard)** — Simulated clickstream through Redis Streams into a Python consumer and FastAPI dashboard. Five-minute run: 7,500 events at 25.00/s, 0 pending; 14 tests.
- **[ML Data Pipeline](https://github.com/auzzybuilds/ml-data-pipeline)** — UCI Adult income model with validation selection and a FastAPI service: test ROC AUC 0.9268, F1 0.7041, accuracy 0.8710; 17 tests.
- **[Data Quality Orchestration](https://github.com/auzzybuilds/data-quality-orchestration)** — Prefect ETL on NYC TLC taxi data: 2.96M raw rows → 2.93M clean, 10/10 raw and 6/6 processed checks, logged failure alerts; 14 tests.

## Additional work

- **[Crucible](https://cruciblelearn.com)** — Learning platform for building real skills. Live at cruciblelearn.com.
- **[rust-map](https://github.com/auzzybuilds/rust-map)** — Interactive Three.js preview of a rust-tone valley map with orbit controls and five camera views. [Live preview](https://auzzybuilds.github.io/rust-map/).
- **Low Poly FPS** — Real-time multiplayer FPS built solo: seven game modes, twelve maps, weapons, mobile controls and cloud telemetry. Private repository.

## Skills

**Languages:** Go, Python, TypeScript, JavaScript, SQL, Luau  
**Systems & backend:** Raft, HNSW, bytecode VMs, RESP2, REST APIs, Server-Sent Events, WebSockets, FastAPI, Node.js, Express, PostgreSQL, SQLite, Redis, Docker, GitHub Actions  
**Data:** DuckDB, dbt, PySpark, pandas, scikit-learn, Prefect  
**Frontend:** React, Next.js, Tailwind CSS, Three.js, HTML and CSS

## Contact

- **Email:** [auzzybuilds@gmail.com](mailto:auzzybuilds@gmail.com)
- **GitHub:** [github.com/auzzybuilds](https://github.com/auzzybuilds)
- **Portfolio:** [auzzybuilds.github.io/auzzy-portfolio](https://auzzybuilds.github.io/auzzy-portfolio/)
