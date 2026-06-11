# Research: sources/perfetto/protos/perfetto/trace/ftrace/ftrace_event_bundle.proto

Source group: `group-007476-df244e3ff851`
Grouped report: `Docs/researches/groups/group-007476-df244e3ff851_research.md`

## `sources/perfetto/protos/perfetto/trace/ftrace/ftrace_event_bundle.proto`
Bundle-level container for per-CPU batches of `FtraceEvent`, with loss markers, compact sched encoding, clock metadata, parse errors, and dynamic generic-event descriptors. Important symbols are `CompactSched`, `FtraceError`, `GenericEventDescriptor`, and `FtraceClock`. Dependencies are `ftrace_event.proto` and `ftrace_stats.proto`; integration role is transport/serialization framing for traced_probes, with risks around clock-domain alignment and incremental-state correctness after data loss.
