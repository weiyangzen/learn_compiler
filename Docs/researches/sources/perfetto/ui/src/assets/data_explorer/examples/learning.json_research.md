# Research: sources/perfetto/ui/src/assets/data_explorer/examples/learning.json

Source group: `group-007572-086cf4d966e3`
Grouped report: `Docs/researches/groups/group-007572-086cf4d966e3_research.md`

## `sources/perfetto/ui/src/assets/data_explorer/examples/learning.json`
- Purpose: general learning/demo graph for Data Explorer interactions such as docking, filtering, branching, interval operations, and multi-child outputs.
- Important symbols/config: examples include `aggregation`, `filter`, `interval_intersect`, and multiple child branches from a single source; instructional `labels` explain UI affordances like docking and filter creation from table interactions.
- Dependencies/integration: depends on the editor/runtime honoring `nodeLayouts` and label overlay metadata; uses multiple disconnected subgraphs to teach different concepts in one asset.
- Risks/study notes: some node layout entries reference IDs not present in `nodes`, which implies stale editor state or tolerated extra metadata; absence of explicit schema version again makes migrations a potential pain point.
