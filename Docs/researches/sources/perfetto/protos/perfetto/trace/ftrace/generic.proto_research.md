# Research: sources/perfetto/protos/perfetto/trace/ftrace/generic.proto

Source group: `group-007476-df244e3ff851`
Grouped report: `Docs/researches/groups/group-007476-df244e3ff851_research.md`

## `sources/perfetto/protos/perfetto/trace/ftrace/generic.proto`
Fallback schema for unknown or dynamically-described ftrace events plus simple kprobe metadata. `GenericFtraceEvent` stores event name and typed name/value fields; `KprobeEvent` adds a small lifecycle enum. Integrated in `ftrace_event.proto` tags `327` and `542`; key risk is reduced type precision/semantic richness compared with dedicated per-event protos.
