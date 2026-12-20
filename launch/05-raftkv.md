## 5. RaftKV — Raft key-value store in Go, standard library only

Repo: https://github.com/verkstaddev/raftkv

**Show HN title (67 chars):**

```
Show HN: RaftKV – Raft key-value store in Go, standard library only
```

**Show HN first comment:**

```
Hey HN, I'm Auzzy. I wrote RaftKV to learn Raft properly by building it, not by
reading about it. It is a three-node replicated key-value store in Go with no
third-party dependencies.

Clients send PUT, GET, DELETE and compare-and-swap to any node. Followers
redirect to the leader, and only committed entries touch the state machine.
Election has randomized timeouts and a persisted vote. Every log append and
vote is fsynced before the node answers. Snapshots compact the WAL and
InstallSnapshot brings a lagging follower back. Reads use ReadIndex: confirm
leadership with a heartbeat quorum, then wait for the state machine to apply at
least that index. There is also a raftctl client and a small benchload tool.

The hardest bugs were at the edges: conflict hints after compaction, committing
entries from old terms only, torn trailing WAL lines on open, and making sure a
follower that gets a snapshot never regresses its applied index. Isolating the
leader in a test and then healing it caught more than a second read of the
paper did.

Measured on a 2-core cloud VM, three local processes: 1,055 PUT/s at 16
workers, 2,214 GET/s at 16 workers, 419 ms failover after kill -9 on the
leader. Single runs on a shared VM; commands and raw output are in
docs/BENCHMARKS.md.

Limits: fixed membership (no add/remove node), Raft RPCs are plain HTTP JSON
without TLS or auth, no dedupe for retried PUTs, snapshots are full-state JSON.

Feedback I'd like: what edge case would you test first? What is the right next
step: batching fsyncs for write throughput, streaming snapshots, or dynamic
membership?

MIT, 29 race-tested test functions, full three-node HTTP tests included.
```

**Reddit — r/golang**

Title:

```
Wrote a Raft key-value store in Go with only the standard library. Looking for review and edge cases I missed
```

Body:

```
Hey r/golang, I'm Auzzy. I built RaftKV to actually learn Raft instead of just
reading the paper and nodding.

What is in it: leader election with persisted term/vote, AppendEntries with
conflict hints, fsync on every append and vote, automatic snapshots plus
InstallSnapshot catch-up, ReadIndex linearizable reads, compare-and-swap,
a three-node HTTP API with follower redirects to the leader, and a small
raftctl client.

Build is plain `go build`. Repo and README:
https://github.com/verkstaddev/raftkv

The bugs that taught me the most: conflict hints after compaction, committing
entries from older terms, torn WAL lines on open, and a follower regressing its
applied index after a snapshot. Isolating the leader in tests and then healing
it caught more than reading the paper again.

Numbers on a 2-core VM (single runs, not tuned): 1,055 PUT/s at 16 workers,
2,214 GET/s at 16 workers, ~400 ms failover after kill -9 on the leader. Raw
output is in docs/BENCHMARKS.md.

Known gaps: no dynamic membership, RPCs are HTTP JSON with no TLS or auth, no
request dedupe for retried PUTs.

I'd really appreciate: a read of the Raft core (internal/raft) if you know the
paper, and what edge case you would test first. What would you add next:
fsync batching, streaming snapshots, or membership changes?
```

**X (under 280 chars):**

```
wrote RaftKV from scratch in Go, stdlib only: leader election, fsync WAL, snapshots, ReadIndex linearizable reads, 3-node HTTP API. 1,055 PUT/s @16 workers, 419 ms failover on a 2-core VM. 29 race-tested funcs. MIT.
https://github.com/verkstaddev/raftkv
```

**LinkedIn:**

```
I wanted to stop reading about Raft and actually feel it. So I wrote RaftKV
from scratch in Go, standard library only.

It is a three-node replicated key-value store: leader election, fsynced WAL,
snapshots with InstallSnapshot catch-up, ReadIndex for linearizable reads, and
an HTTP API where followers redirect to the leader. There is a CLI client and a
load tool in the repo.

The bugs that taught me the most were the boring edges: old-term commits,
conflict hints after compaction, torn WAL lines, and followers regressing
after a snapshot.

Measured on a small VM: ~1,055 PUT/s at 16 workers and ~400 ms failover after
killing the leader. Not tuned; the commands are in the repo.

Repo (MIT, 29 race-tested functions):
https://github.com/verkstaddev/raftkv

If you have implemented consensus, what edge case would you test first?

— Auzzy
```
