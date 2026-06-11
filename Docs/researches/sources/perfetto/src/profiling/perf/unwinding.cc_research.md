# Research: sources/perfetto/src/profiling/perf/unwinding.cc

Source group: `group-007491-2189d9346ef3`
Grouped report: `Docs/researches/groups/group-007491-2189d9346ef3_research.md`

## `sources/perfetto/src/profiling/perf/unwinding.cc`
Implements the dedicated unwinder thread and its state machine. It consumes `UnwindEntry`s, waits for per-process proc-fd readiness, unwinds via either `FramePointerUnwinder`, `unwindstack::Unwinder`, or kernel-supplied frame-pointer callchains, retries on stale maps, symbolizes kernel addresses, and posts completed or skipped samples back to `PerfProducer`. Important details include deferred shutdown handling, sampled-stack overlaying onto `/proc/<pid>/mem`, queue-footprint accounting, periodic cache clearing, and synchronization around global `unwindstack::Elf` cache toggling. Risks are concentrated in concurrency, PID reuse, dependence on mutable libunwindstack global cache state, and long-tail unwind latency affecting queue drain fairness.
