# Research: sources/perfetto/src/profiling/perf/perf_producer.cc

Source group: `group-007491-2189d9346ef3`
Grouped report: `Docs/researches/groups/group-007491-2189d9346ef3_research.md`

## `sources/perfetto/src/profiling/perf/perf_producer.cc`
Core producer implementation for the `linux.perf` data source and metatrace source. It translates `PerfEventConfig` into per-CPU `EventReader`s, emits trace defaults packets, schedules periodic reads, filters sampled processes, coordinates async `/proc/<pid>/{maps,mem}` acquisition, and hands stack samples to a dedicated `Unwinder`. Important local helpers include CPU mask construction from sysfs, clock-id translation, process-shard selection, skip/error enum mapping, and callchain heuristics like `LooksLikeKernelThread()`. Main risks are lifecycle complexity across reader/unwinder/service threads, PID reuse, delayed proc-fd races on Android, queue backpressure causing sample loss, and premature data-source purge on memory guardrails; tests in this subset only directly validate filter logic, not the full state machine.
