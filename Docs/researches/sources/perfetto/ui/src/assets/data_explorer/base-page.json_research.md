# Research: sources/perfetto/ui/src/assets/data_explorer/base-page.json

Source group: `group-007572-086cf4d966e3`
Grouped report: `Docs/researches/groups/group-007572-086cf4d966e3_research.md`

## `sources/perfetto/ui/src/assets/data_explorer/base-page.json`
- Purpose: serialized default Data Explorer graph: slices filtered by a dynamic time range, then aggregated.
- Important symbols/config: node types are `simple_slices`, `time_range_source`, `filter_during`, and `aggregation`; aggregation groups by `process_name` and `thread_name`, with `COUNT(*)`, `COUNT_DISTINCT(name)`, and `SUM(dur)`.
- Dependencies/integration: schema depends on the Data Explorer runtime understanding `nodes`, `rootNodeIds`, and `nodeLayouts`, plus per-node `state` payloads.
- Risks/study notes: there is no explicit schema/version marker in the JSON, so compatibility depends on runtime stability; layout metadata only covers a subset of nodes, implying some placement may be computed or defaulted elsewhere.
