# Research: sources/perfetto/src/trace_processor/importers/syscalls/syscall_tracker.h

Source group: `group-007517-f3a9fee2ed60`
Grouped report: `Docs/researches/groups/group-007517-f3a9fee2ed60_research.md`

## `sources/perfetto/src/trace_processor/importers/syscalls/syscall_tracker.h`
Purpose: runtime tracker that turns syscall enter/exit events into thread-track slices. It is a lazily-created `Destructible` owned off `TraceProcessorContext`.

Important symbols: `Enter` emits `Begin` or `Scoped` for `sys_rt_sigreturn`; `Exit` closes slices; `MaybeTruncateOngoingWriteSlice` forcibly ends `sys_write` slices and increments `stats::truncated_sys_write_duration`; `in_sys_write_` tracks open writes by `utid`. Dependencies: `EventTracker`, `SliceTracker`, `TrackTracker`, storage, context. Risks/study notes: `in_sys_write_` is a simple vector keyed by `utid`, so sparse/high `utid` values can resize it; architecture must be set correctly for names to match the incoming numbers.
