# Research: sources/lttng-modules/src/lttng-statedump-impl.c

Source group: `group-007308-be8d16c6f383`
Grouped report: `Docs/researches/groups/group-007308-be8d16c6f383_research.md`

## `sources/lttng-modules/src/lttng-statedump-impl.c`
Purpose: emits a snapshot of kernel state into trace events when a session starts or on explicit statedump.

Important symbols/configuration: defines many `LTTNG_DEFINE_TRACE()` providers (`process_state`, namespace dumps, interrupts, block devices, network interfaces, statedump start/end); `do_lttng_statedump()` orchestrates enumeration; per-CPU delayed work ensures every online CPU passes through a quiescent syscall-mode point.

Dependencies: heavy kernel introspection APIs across tasks, namespaces, fds, IRQs, block devices, net devices, and CPU topology, plus version-conditional wrappers for evolving kernel structs.

Integration role: called from `lttng_session_enable()` and `lttng_session_statedump()` in `lttng-events.c`. It produces trace records through ordinary LTTng tracepoint events, so statedump content is part of the same trace stream.

Risks: broad kernel-version compatibility surface; many enumeration paths run under RCU/task locks and must avoid sleeping incorrectly; block device and network enumeration have multiple kernel-version branches that are easy to regress.

Study notes: understand it as a tracepoint provider plus orchestrator. The exported entry is simple (`lttng_statedump_start()`), but the file is mostly compatibility-heavy enumeration code.
