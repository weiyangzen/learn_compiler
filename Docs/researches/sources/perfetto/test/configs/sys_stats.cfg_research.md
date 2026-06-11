# Research: sources/perfetto/test/configs/sys_stats.cfg

Source group: `group-007561-9ccefcd7f6a4`
Grouped report: `Docs/researches/groups/group-007561-9ccefcd7f6a4_research.md`

## `sources/perfetto/test/configs/sys_stats.cfg`
Purpose: example config for polling system counters alongside basic trace events. Important config: two ring buffers, `linux.ftrace`, `linux.process_stats` with 10 ms polling, and `linux.sys_stats` with many meminfo/vmstat/stat counters at 100 ms cadence. Dependencies: sys_stats probe support and kernel procfs/sysfs availability. Integration role: mixed event + counter tracing example. Risk/study note: aggressive polling can add overhead.
