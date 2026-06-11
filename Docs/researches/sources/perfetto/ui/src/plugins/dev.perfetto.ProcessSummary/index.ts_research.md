# Research: sources/perfetto/ui/src/plugins/dev.perfetto.ProcessSummary/index.ts

Source group: `group-007599-3c58fd4011f4`
Grouped report: `Docs/researches/groups/group-007599-3c58fd4011f4_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.ProcessSummary/index.ts`
Purpose: attach `GroupSummaryTrack` renderers to process and standalone-thread group nodes already present in the workspace. Important symbols are plugin dependency on `ThreadPlugin`, SQL query over `_process_available_info_summary` / `_thread_available_info_summary`, chips for `debuggable` and `boot image profiling`, and use of `getThreadOrProcUri()`. Dependencies: `GroupSummaryTrack`, thread map from `ThreadPlugin`, and Android metadata tables/functions. Integration role: after load it registers summary tracks and decorates existing workspace nodes with subtitles/chips. Risks/study notes: it relies on workspace nodes already existing at the computed URIs; if absent, registration succeeds but subtitle/chip decoration is skipped. Boot-image profiling badges are only added for `system_server`/`zygote*` based on extracted metadata keys.
