# Research: sources/perfetto/src/profiling/perf/proc_descriptors.cc

Source group: `group-007491-2189d9346ef3`
Grouped report: `Docs/researches/groups/group-007491-2189d9346ef3_research.md`

## `sources/perfetto/src/profiling/perf/proc_descriptors.cc`
Implements proc descriptor acquisition backends. `DirectDescriptorGetter` opens `/proc/<pid>`, validates ownership via `fstat`, then opens `maps` and `mem` with `O_CLOEXEC`; `AndroidRemoteDescriptorGetter` instead signals the target process and receives file descriptors over an inherited Unix socket. Integration role is to hide platform privilege differences from `PerfProducer`. Risks are process-exit races, reliance on Android-side signal/socket setup, and the fact that `OnDataAvailable` assumes two fds arrive in-order with minimal framing.
