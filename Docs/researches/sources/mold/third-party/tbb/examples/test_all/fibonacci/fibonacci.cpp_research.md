# Research: sources/mold/third-party/tbb/examples/test_all/fibonacci/fibonacci.cpp

Source group: `group-007399-430d426cc0e4`
Grouped report: `Docs/researches/groups/group-007399-430d426cc0e4_research.md`

## `sources/mold/third-party/tbb/examples/test_all/fibonacci/fibonacci.cpp`
- Purpose: correctness/coverage example that computes Fibonacci numbers through several serial and parallel TBB mechanisms, then cross-checks all results.
- Important symbols: `value = long long`; matrix-based formulation via `Matrix2x2`; benchmark helper `Measure`; parallel variants `SharedSerialFib`, `ConcurrentHashSerialFib`, `ParallelPipeFib`, `parallel_reduceFib`, `parallel_scanFib`.
- Dependencies: wide TBB surface area including `concurrent_vector`, `concurrent_queue`, `concurrent_hash_map`, `parallel_for`, `parallel_reduce`, `parallel_scan`, `parallel_pipeline`, `spin_mutex`, `queuing_mutex`, `global_control`; standard threading/mutex headers.
- Integration role: exercises many core containers/algorithms in one executable, effectively acting as a smoke test for the TBB library build and runtime behavior.
- Risks: arithmetic intentionally wraps in `long long` for large `n`; several algorithms are deliberately inefficient or contention-heavy; shared-global versions (`SharedA/B/I/N`) are not general-purpose implementations, only synchronization demos; `parallel_scanFib` manually `new[]`/`delete[]`s.
- Study notes: useful for seeing canonical TBB body patterns (`blocked_range`, split constructors, `join`, `reverse_join`); the queue/pipeline examples show concurrent containers used as algorithm building blocks rather than classic producer-consumer queues.
