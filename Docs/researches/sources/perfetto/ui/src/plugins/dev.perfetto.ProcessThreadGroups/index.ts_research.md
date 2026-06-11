# Research: sources/perfetto/ui/src/plugins/dev.perfetto.ProcessThreadGroups/index.ts

Source group: `group-007599-3c58fd4011f4`
Grouped report: `Docs/researches/groups/group-007599-3c58fd4011f4_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.ProcessThreadGroups/index.ts`
Purpose: create the hierarchical workspace grouping for processes, standalone threads, nested threads, and kernel threads. Important symbols are `ProcessThreadGroups` plugin, `processGroups`/`threadGroups` maps, `getGroupForProcess()`, `getGroupForThread()`, and the three grouping passes (`addKernelThreadGrouping`, `addProcessGroups`, `addThreadGroups`). Dependencies: workspace `TrackNode`, trace queries over `_process_available_info_summary`, `_thread_available_info_summary`, `viz.threads`, and display-name helpers including `maybeMachineLabel`. Integration role: foundational grouping plugin consumed by LinuxPerf and likely many other track plugins to place tracks under the right process/thread node. Risks/study notes: kernel threads are pre-grouped under `/kernel` and reuse headless per-thread groups, which affects later process-level track placement. Ordering mixes explicit hints, Chrome-specific ranks, profiling/sample counts, and names; that ordering logic is UI-significant.
