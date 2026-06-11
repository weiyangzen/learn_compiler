# Research: sources/perfetto/ui/src/core_plugins/dev.perfetto.MultiTraceOpen/trace_analyzer.ts

Source group: `group-007582-901420a6531f`
Grouped report: `Docs/researches/groups/group-007582-901420a6531f_research.md`

## `sources/perfetto/ui/src/core_plugins/dev.perfetto.MultiTraceOpen/trace_analyzer.ts`
- Purpose: WASM-backed analyzer that tokenizes a trace enough to determine its leaf trace type before multi-trace opening.
- Important symbols/config: `WasmTraceAnalyzer.analyze()` constructs a `WasmEngineProxy`, enables `tokenizeOnly`, streams file chunks through `TraceFileStream`, queries `__intrinsic_trace_file`, and maps raw `'proto'` to user-facing `'Perfetto'`.
- Dependencies/integration/risks: depends on trace-processor WASM APIs and SQL query result iteration. Risks: rejects container traces with multiple leaf sub-traces; analysis cost still scales with full file streaming; output is intentionally minimal (`format` only).
