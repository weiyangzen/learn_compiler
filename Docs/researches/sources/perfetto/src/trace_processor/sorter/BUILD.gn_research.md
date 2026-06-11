# Research: sources/perfetto/src/trace_processor/sorter/BUILD.gn

Source group: `group-007535-0c25da08347e`
Grouped report: `Docs/researches/groups/group-007535-0c25da08347e_research.md`

## `sources/perfetto/src/trace_processor/sorter/BUILD.gn`
Purpose: GN targets for the sorter and token buffer plus their unit tests.

Important symbols/configuration: `assert(enable_perfetto_trace_processor)` prevents accidental embedder inclusion. `source_set("sorter")` contains `trace_sorter` and `trace_token_buffer`. `perfetto_unittest_source_set("unittests")` builds focused sorter/token-buffer tests.

Dependencies/integration: sorter depends on storage, parser types, stats tracking, systrace line definitions, bump allocator, and trace type helpers.

Risks/study notes: unit tests link both core storage and trace processor headers, so they exercise behavior near pipeline boundaries rather than pure standalone logic.
