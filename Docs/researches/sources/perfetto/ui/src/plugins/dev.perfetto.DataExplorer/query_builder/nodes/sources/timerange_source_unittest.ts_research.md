# Research: sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/nodes/sources/timerange_source_unittest.ts

Source group: `group-007596-6108eb6c26ce`
Grouped report: `Docs/researches/groups/group-007596-6108eb6c26ce_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/nodes/sources/timerange_source_unittest.ts`
- Purpose: regression coverage for static/dynamic time-range behavior, serialization, query generation, and interval cleanup.
- Important symbols: `createMockTrace`, `makeNode`, fake-timer tests around `dispose` and dynamic polling.
- Dependencies: `TimeRangeSourceNode`, `Trace`, `Time`/`TimeSpan`, and test utilities.
- Integration role: fixes the semantic split between stored attrs and runtime values, especially for dynamic nodes whose persisted attrs intentionally omit `start/end`.
- Risks highlighted: disposal bugs would leak polling intervals; dynamic mode immediately overwrites constructor-provided timestamps with current selection/full trace.
- Study notes: tests assert `getStructuredQuery()` can still return a valid “dynamic” query for missing static bounds, even when `validate()` would fail for static editing state.
