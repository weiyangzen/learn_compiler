# Research: sources/perfetto/src/trace_processor/util/profiler_util.cc

Source group: `group-007540-9ae7e3e09fa3`
Grouped report: `Docs/researches/groups/group-007540-9ae7e3e09fa3_research.md`

## `sources/perfetto/src/trace_processor/util/profiler_util.cc`
Purpose: helper logic for profiler/deobfuscation paths, mainly package-name extraction from APK/dex locations and construction of fully-qualified deobfuscated member names. Important functions are local `PackageFromApp`, public `PackageFromLocation`, and `FullyQualifiedDeobfuscatedName`; `PackageFromLocation` hardcodes several known system-app path mappings and reports parse failures via `GlobalStatsTracker`. Integration role: supports attribution/deobfuscation pipelines when symbolic profile data carries filesystem locations. Risks/study notes: package extraction is path-format heuristic and Android-version-specific, with a sizable hardcoded app list that can drift.
