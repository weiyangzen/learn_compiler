# Research: sources/perfetto/src/trace_processor/util/profiler_util.h

Source group: `group-007540-9ae7e3e09fa3`
Grouped report: `Docs/researches/groups/group-007540-9ae7e3e09fa3_research.md`

## `sources/perfetto/src/trace_processor/util/profiler_util.h`
Purpose: declarations for package extraction and deobfuscated-name assembly helpers. Key API is `PackageFromLocation(GlobalStatsTracker*, base::StringView)` and `FullyQualifiedDeobfuscatedName(...)`. Integration role: lightweight shared header for importer/profile code that interprets deobfuscation protos and APK paths. Study note: stats tracking is a required dependency for location parsing.
