# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/wattson/BUILD.gn

Source group: `group-007527-68bba506c1d0`
Grouped report: `Docs/researches/groups/group-007527-68bba506c1d0_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/wattson/BUILD.gn`
- Declares large `perfetto_sql_source_set("wattson")` covering CPU/GPU/TPU power-estimation, task attribution, UI, and curve modules. Integration: build manifest only in this subset, but it shows Wattson is a sizeable modular package. Risk/study note: because only the manifest is visible here, any research on Wattson behavior must stop at module inventory and dependency surface.
