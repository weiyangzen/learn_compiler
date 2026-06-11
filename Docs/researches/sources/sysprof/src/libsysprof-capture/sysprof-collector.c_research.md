# Research: sources/sysprof/src/libsysprof-capture/sysprof-collector.c

Source group: `group-007632-1b9801b92815`
Grouped report: `Docs/researches/groups/group-007632-1b9801b92815_research.md`

## `sources/sysprof/src/libsysprof-capture/sysprof-collector.c`
- Purpose: low-overhead runtime event collector that writes frames into a shared mapped ring buffer obtained from a control socket.
- Important symbols/configuration: `SysprofCollector`, thread-local keys (`collector_key`, `single_trace_key`), environment protocol via `SYSPROF_CONTROL_FD` and the `"CreatRing\0"` request, `COLLECTOR_BEGIN/END` macros, frame emitters for allocation/sample/trace/mark/log/counters.
- Dependencies/integration: depends on `mapped-ring-buffer.h`, capture type layouts, util-private helpers, pthread TLS, sockets/poll, and the global clock. It is the producer-side fast path that a profiler runtime would embed.
- Risks/study notes: several allocation-size calculations use `sizeof (SysprofCaptureAllocation)` / `sizeof (SysprofCaptureSample)` / `sizeof (SysprofCaptureTrace)` times `MAX_UNWIND_DEPTH` instead of `sizeof (SysprofCaptureAddress)`, causing large over-allocation in the ring buffer. `shared_collector`/`is_shared` paths are visible but `is_shared` is never set in the provided code. Frame writing does not appear to validate ring-buffer allocation failure beyond dropping the event.
