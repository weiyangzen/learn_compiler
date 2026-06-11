# Research: sources/perfetto/src/traced/probes/ftrace/ftrace_stats.cc

Source group: `group-007550-cc9e68ace9a1`
Grouped report: `Docs/researches/groups/group-007550-cc9e68ace9a1_research.md`

## `sources/perfetto/src/traced/probes/ftrace/ftrace_stats.cc`
Purpose: serializes in-memory ftrace stats structures into pbzero trace protos. `FtraceStats::Write` emits per-CPU stats, setup errors, optional kprobe stats, symbol stats, and buffer sizes.

Important symbols/configuration: `FtraceCpuStats::Write` is a straight field mapping; `FtraceStats::Write` emits `kprobe_stats` only when hits or misses are non-zero, and omits empty error strings. Integration role: this is the final trace-output boundary for the stats structs defined in the companion header. Study note: serialization is intentionally sparse for optional/error fields.
