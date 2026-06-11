# Research: sources/mold/third-party/tbb/test/tbb/test_scheduler_mix.cpp

Source group: `group-007421-43c059b4f124`
Grouped report: `Docs/researches/groups/group-007421-43c059b4f124_research.md`

## `sources/mold/third-party/tbb/test/tbb/test_scheduler_mix.cpp`
- Purpose: randomized stress test mixing task arenas, enqueue/execute, parallel algorithms, and dynamic arena lifecycle to shake out scheduler races and lifetime bugs.
- Important symbols:
  - `Random`: thread-local RNG wrapper with per-thread `State` objects tracked in a `tbb::concurrent_vector` for cleanup.
  - `aligned_malloc/aligned_free`: platform-specific aligned storage for `task_arena`.
  - `PtrRWMutex<T, Alignment>`: custom pointer-plus-lock-state container encoding a pointer and RW-lock bits in aligned pointer low bits. Supports exclusive/shared locking and `trySet`.
  - `Statistics`: per-thread counters for action categories; currently mostly diagnostic.
  - `LifetimeTracker`: shutdown/reference gate preventing new arena operations while destruction drains in-flight users.
  - `ArenaTable`: fixed-size arena registry with random create/destroy/acquire operations and per-thread lock tracking to avoid recursive self-locking.
  - `actor<...>` specializations and `global_actor`: randomized workload dispatcher choosing arena create/destroy/acquire or `parallel_for` with varying partitioners.
- Dependencies/configuration:
  - Requires TBB task arena, concurrent vector, rw mutex headers, task group, `parallel_for`, `global_control`.
  - Uses `common/utils_concurrency_limit.h`, `spin_barrier.h`.
  - Main test is gated by `#if TBB_USE_EXCEPTIONS`.
- Integration role: broad scheduler stress harness, closer to fuzzing than specification testing.
- Risks:
  - The custom low-bit lock encoding assumes alignment and pointer representation properties; correctness depends on `arenaAligment`.
  - Randomized workloads are nondeterministic and may be hard to minimize when failures occur.
  - `shutdown()` destroys any remaining arenas after a lifetime fence; misuse elsewhere would be catastrophic, though guarded here.
- Study notes:
  - `arenaAfterStealing` and `arenaLevel` model lock-ordering / deadlock avoidance by treating arena index as a resource hierarchy.
  - `globalNumActions` caps total stress work at `100,000,000`.
  - The test intentionally mixes external threads attached via `tbb::attach{}` with internally scheduled work.
