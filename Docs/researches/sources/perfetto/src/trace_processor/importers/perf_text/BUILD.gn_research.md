# Research: sources/perfetto/src/trace_processor/importers/perf_text/BUILD.gn

Source group: `group-007512-424ffba4f10e`
Grouped report: `Docs/researches/groups/group-007512-424ffba4f10e_research.md`

## `sources/perfetto/src/trace_processor/importers/perf_text/BUILD.gn`
- Purpose: GN build definition for perf-text importer pieces.
- Key targets: `perf_text` source set bundles tokenizer/parser; `perf_text_event` exposes event struct; `perf_text_sample_line_parser` isolates line parsing logic.
- Dependencies: sorter, storage, tables, types, `trace_blob_view_reader`, common importer utilities, and minimal profiling proto.
- Study notes: target split mirrors pipeline stages and keeps pure parsing reusable/testable.
