# Research: sources/perfetto/protos/perfetto/trace/sys_stats/BUILD.gn

Source group: `group-007477-011ef96044b2`
Grouped report: `Docs/researches/groups/group-007477-011ef96044b2_research.md`

## `sources/perfetto/protos/perfetto/trace/sys_stats/BUILD.gn`
Purpose: declares the sys-stats proto library. Important config: depends on `../../common:@TYPE@`, source is `sys_stats.proto`. Integration role: packages Linux system-stat counters for trace usage. Risk/study note: a single schema covers many optional counter families.
