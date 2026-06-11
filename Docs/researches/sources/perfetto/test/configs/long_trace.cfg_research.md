# Research: sources/perfetto/test/configs/long_trace.cfg

Source group: `group-007561-9ccefcd7f6a4`
Grouped report: `Docs/researches/groups/group-007561-9ccefcd7f6a4_research.md`

## `sources/perfetto/test/configs/long_trace.cfg`
Purpose: documented example for long-running periodic file flushing. Important config: `write_into_file`, 30-minute duration, `file_write_period_ms: 2500`, `flush_period_ms: 20000`, 32 MB ring buffer, scheduler/power ftrace, and `linux.process_stats`. Dependencies: traced probes and streaming-to-file session semantics. Integration role: canonical long-trace pattern. Study note: comments explain buffer sizing rationale and why periodic flush reduces need for full-sort import.
