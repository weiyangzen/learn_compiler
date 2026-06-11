# Research: sources/perfetto/src/trace_processor/importers/memory_tracker/BUILD.gn

Source group: `group-007510-471c5882fad0`
Grouped report: `Docs/researches/groups/group-007510-471c5882fad0_research.md`

## `sources/perfetto/src/trace_processor/importers/memory_tracker/BUILD.gn`
- Purpose: build rules for memory graph processing library and its tests.
- Important symbols/configuration: `source_set("graph_processor")` and `perfetto_unittest_source_set("unittests")`.
- Dependencies: exported trace-processor importer interfaces plus base/ext-base; tests depend on gtest and local base.
- Integration role: packages graph-processing logic as a reusable importer-side library with dedicated unit coverage.
- Risks: only graph-related sources are included here; higher-level importer wiring is outside this subset.
