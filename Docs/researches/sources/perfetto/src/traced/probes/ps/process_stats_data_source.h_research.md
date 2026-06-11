# Research: sources/perfetto/src/traced/probes/ps/process_stats_data_source.h

Source group: `group-007551-20b46b6eb29b`
Grouped report: `Docs/researches/groups/group-007551-20b46b6eb29b_research.md`

## `sources/perfetto/src/traced/probes/ps/process_stats_data_source.h`
Declares the process-stats probe, its test seams, and its internal caches. Key design elements are `CachedProcessStats`, `SeenPid`, virtual `/proc` accessors for tests, public `OnPids`/`OnRenamePids`/`OnFds`, and private helpers for packet lifecycle and procfs parsing. Integration role is dual: periodic sampler plus consumer of ftrace-derived metadata via `ProbesProducer`; study note: `seen_pids_` tracks Linux “PID” in kernel terms (effectively TIDs), which matters when reasoning about thread/main-process emission.
