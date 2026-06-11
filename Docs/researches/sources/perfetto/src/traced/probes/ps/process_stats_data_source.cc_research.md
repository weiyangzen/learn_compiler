# Research: sources/perfetto/src/traced/probes/ps/process_stats_data_source.cc

Source group: `group-007551-20b46b6eb29b`
Grouped report: `Docs/researches/groups/group-007551-20b46b6eb29b_research.md`

## `sources/perfetto/src/traced/probes/ps/process_stats_data_source.cc`
Implements `linux.process_stats`, combining one-shot process-tree snapshots with optional periodic `/proc` stats sampling and on-demand updates from ftrace metadata. Important symbols/config: `ProcessStatsConfig` decoding, `seen_pids_`, `CachedProcessStats`, `WriteAllProcesses`, `OnPids`, `OnRenamePids`, `OnFds`, `WriteAllProcessStats`, `WriteMemCounters`, `WriteProcessRuntimes`, `ClearIncrementalState`, and packet state (`cur_packet_`, `cur_ps_tree_`, `cur_ps_stats_`, latched scan-start timestamp). Dependencies include `/proc` files, task scheduling, pbzero process-tree/process-stats protos, and producer-side callbacks from ftrace; risks/study notes: PID reuse and rename invalidation are subtle, parsing assumes permissive numeric conversions, kernel-thread detection depends on `status`, and the mixed tree/stats packet state machine is compact but fragile.
