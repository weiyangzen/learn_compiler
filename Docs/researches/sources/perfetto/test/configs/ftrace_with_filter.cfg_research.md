# Research: sources/perfetto/test/configs/ftrace_with_filter.cfg

Source group: `group-007561-9ccefcd7f6a4`
Grouped report: `Docs/researches/groups/group-007561-9ccefcd7f6a4_research.md`

## `sources/perfetto/test/configs/ftrace_with_filter.cfg`
Purpose: ftrace config with a trace-level bytecode filter. Important config: scheduler/process ftrace events, `linux.process_stats`, and `trace_filter.bytecode` comment-described as allowing only `sched_switch`. Dependencies: service-side filter bytecode execution. Integration role: fixture for testing packet filtering beyond datasource selection. Risk/study note: raw bytecode is opaque and fragile without generator context.
