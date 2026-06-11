# Research: sources/perfetto/include/perfetto/ext/traced/sys_stats_counters.h

Source group: `group-007463-962594506198`
Grouped report: `Docs/researches/groups/group-007463-962594506198_research.md`

## `sources/perfetto/include/perfetto/ext/traced/sys_stats_counters.h`
Static mapping tables from kernel text keys to generated proto enum ids for meminfo and vmstat, plus builders that produce id-indexed name vectors. Integration role is parse/emit glue between `/proc` text sources and protobuf counter enums. Main risk is schema drift: if pbzero enum ids or names change, these arrays must stay synchronized manually.
