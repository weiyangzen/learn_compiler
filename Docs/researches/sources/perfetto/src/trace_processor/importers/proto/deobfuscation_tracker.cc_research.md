# Research: sources/perfetto/src/trace_processor/importers/proto/deobfuscation_tracker.cc

Source group: `group-007513-ae564947eb25`
Grouped report: `Docs/researches/groups/group-007513-ae564947eb25_research.md`

## `sources/perfetto/src/trace_processor/importers/proto/deobfuscation_tracker.cc`
Performs EOF-time deobfuscation of Java stack frames and heap graph classes/fields using stored mapping packets. Core stages are `BuildJavaFrameMaps`, optional package guessing from process/package/callsite context, `DeobfuscateProfiles` with line-aware inline-chain reconstruction via `symbol_table`, and `DeobfuscateHeapGraph`/`DeobfuscateHeapGraphClass` updating heap graph tables. Dependencies are stack-profile, heap-graph, metadata, package list, process/thread/perf sample tables, plus profiler utility helpers like `PackageFromLocation` and type normalization/denormalization. Risks are substantial: package inference is heuristic, ambiguous mappings collapse to `"Name1 | Name2"` strings when line info is missing, and all work is deferred until extraction completes, so memory and ordering assumptions are important.
