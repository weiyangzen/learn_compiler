# Research: sources/perfetto/src/trace_processor/importers/art_hprof/art_heap_graph_resolver.cc

Source group: `group-007502-c87c09b82021`
Grouped report: `Docs/researches/groups/group-007502-c87c09b82021_research.md`

## `sources/perfetto/src/trace_processor/importers/art_hprof/art_heap_graph_resolver.cc`
- Purpose: post-processing pass that resolves references, decodes field values and arrays, marks reachability, decodes Java strings, computes self sizes, and attributes native sizes.
- Important symbols/config: `ReadBigEndian` helpers interpret HPROF payloads; `MarkReachableObjects` skips `java.lang.ref.Reference.referent` for weak/phantom/finalizer classes; `DecodeJavaString` supports byte- and char-backed string arrays; `CalculateNativeSizes` follows Cleaner -> CleanerThunk -> NativeAllocationRegistry chains.
- Dependencies/integration: mutates `objects_`, `classes_`, and `roots_` in place and updates `stats_tracker` on malformed data.
- Risks/study notes: class-hierarchy walking is depth-capped at 100; string decoding assumes classic `value`/`offset`/`count` layouts and may miss newer compact-string variants beyond byte/char arrays; object-array reference names are synthetic `"[i]"`.
