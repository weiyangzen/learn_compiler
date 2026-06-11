# Research: sources/perfetto/protos/perfetto/trace/ftrace/ftrace_stats.proto

Source group: `group-007476-df244e3ff851`
Grouped report: `Docs/researches/groups/group-007476-df244e3ff851_research.md`

## `sources/perfetto/protos/perfetto/trace/ftrace/ftrace_stats.proto`
Schema for ftrace buffer health and parser diagnostics. `FtraceCpuStats` models kernel per-CPU ring-buffer stats, `FtraceStats` aggregates trace-start/end snapshots and config/runtime failures, and `FtraceParseStatus` enumerates ABI/read/parser failure classes. Integrated with `FtraceEventBundle`; study note is that this is the main evidence source for distinguishing trace gaps caused by kernel overruns vs Perfetto parse bugs.
