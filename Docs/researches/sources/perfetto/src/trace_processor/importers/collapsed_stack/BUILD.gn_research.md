# Research: sources/perfetto/src/trace_processor/importers/collapsed_stack/BUILD.gn

Source group: `group-007503-a8c228863ceb`
Grouped report: `Docs/researches/groups/group-007503-a8c228863ceb_research.md`

## `sources/perfetto/src/trace_processor/importers/collapsed_stack/BUILD.gn`
Purpose: defines the `collapsed_stack` source set for a text importer of Brendan Gregg-style collapsed stacks.

Important symbols/configuration:
- Sources are only `collapsed_stack_trace_reader.cc/.h`.
- Depends on common importer infrastructure, storage/types, generated profiler tables, and `trace_blob_view_reader`.

Dependencies/integration:
- `../../tables:tables_python` and `../../storage` show this importer writes directly into Perfetto tables rather than sorter events.
- `../../importers/common` provides the `ChunkedTraceReader` base and mapping/stack profile helpers used by the implementation.

Risks/study notes:
- Minimal target boundary; almost all semantics live in the reader implementation.
- Build dependency on profiler tables signals this importer contributes aggregate profile/sample data, not generic slices/counters.
