# Research: sources/perfetto/src/trace_processor/importers/syscalls/syscall_tracker_unittest.cc

Source group: `group-007517-f3a9fee2ed60`
Grouped report: `Docs/researches/groups/group-007517-f3a9fee2ed60_research.md`

## `sources/perfetto/src/trace_processor/importers/syscalls/syscall_tracker_unittest.cc`
Purpose: verifies basic syscall naming and slice behavior. It builds a minimal `TraceProcessorContext`, replaces `SliceTracker` with a mock, and checks interactions.

Important coverage: unknown syscall numbers produce synthetic names, `sys_rt_sigreturn` is emitted as `Scoped`, ARM64 and x86_64 mappings translate the right IDs to `sys_read`, and oversized syscall numbers are ignored. Study note: tests only cover naming/dispatch behavior, not `sys_write` truncation or the architecture-mismatch TODO.
