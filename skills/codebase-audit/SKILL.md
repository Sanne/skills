---
name: codebase-audit
description: Run a codebase-wide efficiency, reliability, concurrency, and build/runtime audit across a repository (and its sibling repositories, if any), then execute findings in phased PRs. Use when asked to audit performance, binary or bundle size, startup latency, memory or resource leaks, deadlocks, race conditions, unsafe operations, or outdated benchmarks and performance notes.
---

# Codebase audit

A structured, repeatable procedure for auditing any codebase (and related sibling repositories, where applicable) for efficiency, reliability, concurrency, and build or runtime hygiene.

## 1. Separate hard invariants from revisitable decisions

Read both layers before raising findings so proposals neither weaken security nor accept stale benchmarks uncritically.

- **Hard invariants (never loosen without the maintainer's decision):**
  - Repository rules and contributor guides (`CLAUDE.md`, `AGENTS.md`, `.claude/rules/`, `CONTRIBUTING.md`, architecture/security docs, and architecture decision records).
  - Security boundaries, isolation guarantees, credential handling, fail-closed checks, trust boundaries, and public API or wire-compatibility contracts.
  - Automated architecture, style, or safety gate tests in the test suite.
- **Historical performance rationale (read to understand *why*, then challenge where premises shifted):**
  - Design docs (including "Considered and deferred" sections), benchmark logs, and performance notes.
  - Treat old benchmarks as dated evidence, not permanent truth.
  - Check whether newer changes invalidated an earlier trade-off or moved where the real bottleneck sits.
  - Look both inside the codebase (new features, refactors, changed call frequencies, or earlier optimization passes that shifted the profile) and in runtimes, compilers, frameworks, dependencies, or OS upgrades.

## 2. Run parallel read-only reconnaissance across subsystems

First map the repository's modules, languages, entry points, and build configuration.
Then split the read-only sweep across parallel research passes so no single context window skims the whole repository shallowly.

Adapt the passes to the project's architecture, covering every angle that applies:

1. **Build, packaging, startup & initialization:**
   - Cold-start latency, eager vs lazy initialization, reflection/service-loader overhead, bundled assets or dependencies, and binary or bundle size.
   - Compiler, linker, AOT, or native-image configuration: build-time vs run-time initialization, dead-code pruning, platform-specific pruning, locale-independent static formatters, and build-time guards.
2. **Hot paths, transport & interactive latency:**
   - Redundant network, RPC, REST, IPC, or database round-trips and N+1 lookups on frequent commands or request paths.
   - Framing overhead, unnecessary buffer copies, redundant hashing or serialization, and avoidable subprocess forks.
3. **Build pipelines, scripts & operational tooling:**
   - Provisioning, packaging, CI, and helper scripts (shell quoting, exit-code checks on pipelines, `trap` cleanup of mounts/loops/temp files, bounded waits, and cache invalidation).
   - Redundant build steps, unbatched operations, and fragile failure-cleanup paths.
4. **Long-running daemons, servers & UI/event loops:**
   - Blocking I/O, synchronous disk access, or heavy locks on event-loop or UI render threads.
   - Idle polling or spinning timers, per-request or per-frame allocations, cache key granularity, and missing backpressure.
5. **Reliability, leaks, concurrency & unsafe operations (cross-cutting):**
   - **Leaks:** unclosed HTTP clients, connections, channels, streams, file descriptors, or temp files; uncancelled timers; unbounded maps, queues, or caches in long-lived processes; leaked threads or orphaned child processes (timeout and cancellation hygiene).
   - **Deadlocks & races:** lock-ordering cycles, blocking I/O or callbacks under locks, event-loop or context-thread races, swallowed interrupts, shutdown-hook races, and check-then-act TOCTOU races.
   - **Unsafe operations:** symlink, permission, and ownership checks; shell or command injection; path traversal; unbounded reads or allocations on untrusted inputs; silent `catch` blocks or fail-open error paths; and blind spots in static or build-time guards.
6. **Stale assumptions & performance-note hygiene:**
   - Review performance notes and deferred design decisions for premises or measurements that are now outdated.
   - Flag factual drift between docs or comments and the current code, and mark obsolete benchmark sections to re-measure and prune once superseded.

## 3. Verify claims against live source and production-like builds

- Verify every finding directly against the current default branch with exact file and line citations.
- Never assume a flag, heap limit, timeout, resource include, or error contract without reading the current build files, source, and existing tests.
- **Keep fast edit-loop builds separate from benchmarks:**
  - Use quick or debug builds only for fast compile/test loops, static guard verification, and functional or syscall (`strace`) checks.
  - Never quote latency, throughput, memory/RSS, or binary/bundle size from debug, unoptimized, or instrumented builds.
- **Benchmark like a release:**
  - Use the repository's actual release build configuration (optimization level, LTO, PGO, minification/tree-shaking, etc.) for all performance measurements, binary-size audits, and performance-note updates.
  - Where the project uses Profile-Guided Optimization (PGO), collect, merge, and apply representative profiles as the release workflow does, and verify profile quality before comparing numbers.
- Be explicit about what was verified locally and what was not runnable in the current environment (for example, live daemons, other operating systems, or missing toolchains).

## 4. Classify findings and plan in two phases

Present the full verified report and a prioritized Top-10 summary before editing code.
Ask the user whether to keep the report local or record it in a GitHub issue, and confirm before starting implementation.

Group findings into four buckets, ranked by impact and severity:

1. **Correctness, leaks & safety fixes (Phase 1):** deadlocks, races, resource or memory leaks, unsafe operations, and fail-open bugs.
2. **Clear efficiency wins (Phase 1):** strictly better optimizations that need no benchmark to justify (eliminating redundant round-trips, N+1 calls, event-loop or UI-thread blocking, idle spinning, unnecessary forks or hashing, and dead-code or build-host leaks).
3. **Decisions worth challenging (Phase 2):** old benchmarks or deferred ideas whose premises have shifted; state the old premise, what changed since, and how to re-measure.
4. **Trade-offs needing benchmarks first (Phase 2):** tuning or structural trade-offs (buffer sizes, GC or allocator settings, compiler/PGO flags, caching policies, platform-specific paths).

### Why two phases

Implement and land **Phase 1 (Buckets 1 and 2) first**, before running heavier benchmarks or evaluating **Phase 2 (Buckets 3 and 4)**.
Straightforward correctness and structural wins do not need benchmarking to justify, and landing them first removes noise and shifts the profile so Phase 2 measures the cleaned-up baseline.
If the project uses PGO or profile-based tuning, re-collect profiles after Phase 1 lands so layout and inlining reflect the updated hot paths.

## 5. Ship clean PRs and prune stale performance notes

- Split implementation into small, single-concern PRs on disjoint files where possible (and companion PRs in sibling repositories where a fix belongs there).
- Check existing unit and integration tests for intentional contracts before changing error propagation, cleanup ordering, or bundled resources.
- Add behaviour tests rather than implementation-detail tests, and run the repository's gate or lint tests alongside affected suites.
- Update relevant design docs in the same PR.
- Keep performance notes current, not append-only: when a re-measurement confirms a new direction or a mechanism has been replaced, replace or prune the superseded measurements instead of stacking contradictory tables beside them.
- Keep historical performance notes only where they still justify an active decision cited by design docs.
- Note follow-ups or measurements that require another host or environment clearly in PR descriptions or follow-up issues.
