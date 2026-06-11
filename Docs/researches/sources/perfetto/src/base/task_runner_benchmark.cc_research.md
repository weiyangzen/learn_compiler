# Research: sources/perfetto/src/base/task_runner_benchmark.cc

Source group: `group-007485-54b45958ec22`
Grouped report: `Docs/researches/groups/group-007485-54b45958ec22_research.md`

## `sources/perfetto/src/base/task_runner_benchmark.cc`
Google Benchmark workload comparing `UnixTaskRunner` and `LockFreeTaskRunner` under single-threaded chaining and bursty multi-threaded contention. Important symbols are synthetic `Rotate`/`Hash` workload and the two benchmark templates. Integration role is performance characterization, not correctness; study notes are that the benchmark intentionally mixes queue churn with moderate CPU work and uses `WaitableEvent` to synchronize posting bursts.
