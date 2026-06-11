# Research: sources/sysprof/src/libsysprof/sysprof-scheduler-details.c

Source group: `group-007636-3835035f8c79`
Grouped report: `Docs/researches/groups/group-007636-3835035f8c79_research.md`

## `sources/sysprof/src/libsysprof/sysprof-scheduler-details.c`
Purpose: instrument that records scheduler switch intervals as marks by subscribing to the `sched:sched_switch` tracepoint on every CPU. Important symbols/config: runtime parsing of `/sys/kernel/debug/tracing/events/sched/sched_switch/format` to discover event ID and field offsets, `last_switch_times[cpu]`, per-CPU perf tracepoint streams, and mark creation in `sysprof_scheduler_details_event_cb()`. Dependencies: perf-event-stream, proc/debugfs file access via `sysprof_get_proc_file_bytes()`, line-reader, recording writer. Integration: enriches captures with scheduler timeline annotations. Risks/study notes: depends on debug tracing format availability and exact field names/sizes; parsed `prev_state` is not currently used except for extraction; code filters out `swapper/*` to reduce noise.
