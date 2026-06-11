# Research: sources/perfetto/src/traceconv/trace_to_profile.cc

Source group: `group-007545-32630d11444b`
Grouped report: `Docs/researches/groups/group-007545-32630d11444b_research.md`

## `sources/perfetto/src/traceconv/trace_to_profile.cc`
- Purpose: main trace-to-pprof orchestrator; loads a trace, optionally enriches it, detects or respects requested profile mode, invokes `TraceToPprof`, and writes `.pb` files to an output directory.
- Important symbols/config: `DetectConversionMode` checks intrinsic tables for allocator/perf/heap-graph presence; `MaybeSymbolize` and `MaybeDeobfuscate` ingest extra packets back into TP; `GetDestinationDirectory` creates either user-specified or random temp dirs.
- Risk/study notes: ambiguous traces with multiple profile kinds intentionally error and require explicit flags; output naming conventions are mode-specific and become part of CLI/user expectations.
