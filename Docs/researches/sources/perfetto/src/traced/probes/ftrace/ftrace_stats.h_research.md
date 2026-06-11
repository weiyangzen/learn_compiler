# Research: sources/perfetto/src/traced/probes/ftrace/ftrace_stats.h

Source group: `group-007550-cc9e68ace9a1`
Grouped report: `Docs/researches/groups/group-007550-cc9e68ace9a1_research.md`

## `sources/perfetto/src/traced/probes/ftrace/ftrace_stats.h`
Purpose: defines lightweight POD-like containers for aggregated ftrace statistics and setup failures. `FtraceCpuStats`, `FtraceKprobeStats`, `FtraceSetupErrors`, and `FtraceStats` separate runtime collection from proto serialization.

Important symbols/configuration: `kernel_symbols_parsed`, `kernel_symbols_mem_kb`, per-CPU buffer sizes, and kprobe hit/miss counters are top-level summary fields; each struct exposes a `Write` method only where serialization is needed. Integration role: used by tracing control/reporting paths to summarize ftrace health. Risk/study note: fields are largely unvalidated raw counters, so correctness depends on upstream collectors.
