# Research: sources/perfetto/test/configs/ftrace_largebuffer.cfg

Source group: `group-007561-9ccefcd7f6a4`
Grouped report: `Docs/researches/groups/group-007561-9ccefcd7f6a4_research.md`

## `sources/perfetto/test/configs/ftrace_largebuffer.cfg`
Purpose: long-duration write-into-file ftrace config sized for sustained capture. Important config: 16 MB ring buffer, selected scheduler/power/workqueue events, explicit producer SHM size, two-hour duration, 4 GB max file, 500 ms file write period. Dependencies: traced probes and file-writing session support. Integration role: stress/soak style tracing preset. Risk/study note: storage consumption can be very large.
