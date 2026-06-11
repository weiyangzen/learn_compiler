# Research: sources/perfetto/src/trace_processor/util/trace_type.cc

Source group: `group-007542-40b377418b0a`
Grouped report: `Docs/researches/groups/group-007542-40b377418b0a_research.md`

## `sources/perfetto/src/trace_processor/util/trace_type.cc`
Purpose: heuristic trace-format detector for many ingestion paths.

Important symbols/configuration: magic constants for Fuchsia, perf, zip, gzip, ART, tar, simpleperf, protobuf packet tags, and helpers `MatchesMagic`, `IsProtoTraceWithSymbols`, `IsPprofProfile`, `IsCollapsedStackLine`, and `IsCollapsedStackFormat`. `GuessTraceType` orders checks carefully across binary magics, JSON/XML prefixes, systrace variants, protobuf-based formats, and Android dumpstate signatures. `TraceTypeToString` and `IsContainerTraceType` expose enum metadata.

Dependencies/integration: depends on protozero parsing, Android logcat detection, and perf-text detection. This is central routing logic before choosing importers/decompressors.

Risks/study notes: detection is heuristic and order-sensitive; false positives are possible for textual formats with overlapping prefixes. The collapsed-stack and pprof recognizers are intentionally shallow and may reject unusual-but-valid inputs.
