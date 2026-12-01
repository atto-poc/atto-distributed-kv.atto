# atto-distributed-kv.atto

Partitioned transactional key-value storage with replication, routing and rebalancing.

## Proof of concept

Move a shard while serving reads and compare recovered state after a node restart.

## Status

This repository currently documents the proposed scope.

<!-- atto-poc-roadmap-v1 -->
## Implementation roadmap

**First executable demonstration:** Route writes across two shards and restart replica.

### Architecture
- partition router
- shard actor
- replica coordinator
- storage adapter

Keep state in explicit owners; use typed operations and bounded queues, with deterministic fixtures before real I/O.

### Milestones
1. Define state, operations, errors and a reference oracle; create an Atto package and runnable entry point if absent.
2. Implement the listed components and compare the demo with the oracle.
3. Add applicable actor isolation, cancellation, resource limits, and negative cases for invalid input, overload and duplicates.
4. Add applicable persistence and transport; test interruption, recovery, and deterministic replay.
5. Check the invariant below via property tests and bounded model checking/SMT where practical; document assumptions and counterexamples.
6. Qualify real guest execution and benchmark the fixed workload (throughput, p50/p95/p99 latency, peak memory, allocations).

### Acceptance criteria
- Document consistency; ownership epochs prevent stale writes.
- Explicitly distinguish planned, implemented, and executed behavior; do not claim production readiness.
- Qualify applicable Java, Rust, LLVM, Forge, Cranelift, .NET, WASM and JS targets separately; AOT and zero-guest-GC where supported. Record pinned source/compiler SHA, command, runner and outcome; zero-step CI is NOT_EXECUTED and host-only tests do not certify guests.
- Keep negative tests, formal assumptions and reproducible workload fixtures. Report compiler/runtime/library gaps to canonical repositories.

Suggested layout: `src/` domain and adapters; `tests/` reference fixtures; `formal/` models; `bench/` workloads; `docs/` evidence. See [Atto specification](https://github.com/atto-lang/atto-spec) and [POC conformance](https://github.com/atto-poc/atto-poc-conformance).
<!-- /atto-poc-roadmap-v1 -->

<!-- atto-poc-implementation-v2 -->
## Detailed implementation design (proposed)

### Components and ownership
Partition directory, replica group, routing layer, versioned key store. Define typed operations and explicit error outcomes; state mutation belongs to a single identified owner.

### Algorithm and milestones
Define hash partitioning and explicit membership epochs; start with primary plus replication, quorum semantics documented per operation; perform rebalance using snapshot plus ordered delta, fence stale owners.

### Executable acceptance workload
Write 1000 keys, restart replica, move one partition and compare all reads to reference; test minority and duplicate requests.

### Formal obligations
Check acknowledged write durability under stated failure model, no stale-owner commits, key ownership exclusivity. Document model bounds, assumptions and counterexamples; distinguish model evidence from implementation evidence.

### Benchmark
Read/write p99, skew under hot keys and rebalance time. Record workload, source/compiler SHAs, runner, raw measurements and allocation/peak-memory data.

### Delivery gates
- Deterministic Atto fixture, independent oracle and negative tests.
- Real guest integration, bounded resource tests and failure injection.
- Formal checks and separate applicable backend qualification; AOT and zero-guest-GC require measured evidence. Host-only and zero-step CI do not certify guest execution.
<!-- /atto-poc-implementation-v2 -->
