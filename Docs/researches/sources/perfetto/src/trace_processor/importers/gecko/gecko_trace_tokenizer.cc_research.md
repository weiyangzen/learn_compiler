# Research: sources/perfetto/src/trace_processor/importers/gecko/gecko_trace_tokenizer.cc

Source group: `group-007510-471c5882fad0`
Grouped report: `Docs/researches/groups/group-007510-471c5882fad0_research.md`

## `sources/perfetto/src/trace_processor/importers/gecko/gecko_trace_tokenizer.cc`
- Purpose: parses whole Gecko JSON profiles, supports both legacy and preprocessed schemas, builds callsites/samples/markers, and pushes normalized `GeckoEvent`s into the sorter.
- Important symbols: internal `GeckoThread`/`LegacyTable`, JSON parsing helpers (`ParseFrameTable`, `ParseStackTable`, `ParseSamplesTable`, `ParseMarkersTable`, `ParseGeckoProfile`), frame interning, and `Process*` routines for stacks/samples/markers.
- Dependencies: `SimpleJsonParser`, `ClockTracker`, `StackProfileTracker`, `MappingTracker`, `TraceStorage`, `GeckoTraceParser`.
- Integration role: importer front-end for Firefox/Gecko profiler exports; resolves string tables, stack tables, shared blocks, marker categories, and converts file-clock milliseconds to trace time.
- Risks: whole input is buffered in `pending_json_` until `OnPushDataToSorter`, so memory use scales with entire file; many malformed rows are skipped by bounds checks rather than reported; shared/thread mixing logic assumes either legacy or preprocessed compatibility but has limited validation.
- Study notes: frame names like `"foo (in libbar)"` are split to create/reuse dummy mappings; marker arrays are treated as index-aligned and truncated to the smallest length.
