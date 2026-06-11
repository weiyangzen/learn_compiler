# Research: sources/perfetto/src/trace_processor/util/profile_builder.cc

Source group: `group-007540-9ae7e3e09fa3`
Grouped report: `Docs/researches/groups/group-007540-9ae7e3e09fa3_research.md`

## `sources/perfetto/src/trace_processor/util/profile_builder.cc`
Purpose: builds a `perftools.profiles.Profile` proto from trace processor profiling tables, deduplicating strings/mappings/functions/locations and aggregating samples by stack. Important machinery includes nested `StringTable`, `SampleAggregator`, mapping/function/location staging, JIT/V8/symbol lookup paths, annotation-aware naming, `GetLocationIdsForCallsite`, and main-binary heuristics in `GuessMainBinary`. Dependencies are extensive: storage tables, string pool, demangler, protozero, `AnnotatedCallsites`, and pprof protozero definitions; integration role is the core export path from Perfetto profiling data to pprof-compatible output. Risks/study notes: correctness depends on many table schemas/cursors, annotation suffixing changes aggregation semantics intentionally, and several heuristics are acknowledged as basic rather than canonical.
