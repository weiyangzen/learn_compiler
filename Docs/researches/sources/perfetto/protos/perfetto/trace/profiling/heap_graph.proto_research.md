# Research: sources/perfetto/protos/perfetto/trace/profiling/heap_graph.proto

Source group: `group-007477-011ef96044b2`
Grouped report: `Docs/researches/groups/group-007477-011ef96044b2_research.md`

## `sources/perfetto/protos/perfetto/trace/profiling/heap_graph.proto`
Purpose: encodes managed heap object graphs for Android Runtime. Important symbols: `HeapGraphRoot`, `HeapGraphType`, `HeapGraphObject`, top-level `HeapGraph` with incremental dump support (`continued`, `index`) and intern-like `field_names`/`location_names`. Dependencies: public-imports `deobfuscation.proto` and imports `profile_common.proto` for `InternedString`. Integration role: `TracePacket.heap_graph`. Risks/study: space-saving encodings (`id_delta`, `reference_field_id_base`, packed IDs) require careful decoder logic; liveness is derived from roots, not explicit flags.
