# Research: sources/perfetto/test/configs/rss_stat.cfg

Source group: `group-007561-9ccefcd7f6a4`
Grouped report: `Docs/researches/groups/group-007561-9ccefcd7f6a4_research.md`

## `sources/perfetto/test/configs/rss_stat.cfg`
Purpose: small config to exercise throttled RSS-stat tracing. Important config: 512 KB discard buffer, `linux.ftrace` with `sched_switch`, `kmem/rss_stat`, and `throttle_rss_stat: true`, 10-second duration. Dependencies: kernel `rss_stat` tracepoint support. Integration role: focused fixture for RSS-stat behavior. Risk/study note: no separate process-stats datasource, so interpretation stays event-centric.
