# Research: sources/perfetto/src/profiling/memory/client_api_benchmark.cc

Source group: `group-007489-8d9b0324b524`
Grouped report: `Docs/researches/groups/group-007489-8d9b0324b524_research.md`

## `sources/perfetto/src/profiling/memory/client_api_benchmark.cc`
- Purpose: microbenchmarks the public heap profiling API under several sampling regimes and enabled/disabled heap states.
- Important symbols/config: custom benchmark-local `ConstructClient` returns a synthetic `Client` backed by a local socketpair and infinite-capacity test ring buffer; `GetHeapId()` lazily registers a single benchmark heap.
- Dependencies: Google Benchmark, public heap profile API, `Client`, `SharedRingBuffer`, and the factory hook mechanism from `client_api_factory.h`.
- Integration role: provides performance baselines for API overhead independent of the full daemon/unwinder stack.
- Risks: benchmark global state (`g_client_config`, `g_shmem_fd`, static heap id) is reused across benchmark functions; it is suited to single-process benchmark execution, not isolation-heavy scenarios.
- Study notes: the benchmark distinguishes sampled allocations (`3200` at interval `32000`), rarely sampled allocations (`1` at huge interval), explicit samples, and disabled-heap fast paths.
