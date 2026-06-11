# Research: sources/perfetto/src/profiling/perf/traced_perf.cc

Source group: `group-007491-2189d9346ef3`
Grouped report: `Docs/researches/groups/group-007491-2189d9346ef3_research.md`

## `sources/perfetto/src/profiling/perf/traced_perf.cc`
Implements the standalone `traced_perf` daemon main loop. It parses `--background` and `--version`, optionally daemonizes, chooses `DirectDescriptorGetter` or `AndroidRemoteDescriptorGetter` based on build flag, creates `PerfProducer`, optionally notifies a file descriptor once all data sources are registered, then connects to the tracing service and runs the task runner. Important configuration is environment-driven on Android (`ANDROID_SOCKET_traced_perf`) and for startup sync (`TRACED_PERF_NOTIFY_FD`). Risks are mostly operational: inherited socket/env correctness, backgrounding behavior, and dependence on platform task-runner/socket integration.
