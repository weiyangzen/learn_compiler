# Research: sources/perfetto/include/perfetto/ext/trace_processor/importers/memory_tracker/graph_processor.h

Source group: `group-007463-962594506198`
Grouped report: `Docs/researches/groups/group-007463-962594506198_research.md`

## `sources/perfetto/include/perfetto/ext/trace_processor/importers/memory_tracker/graph_processor.h`
Pure algorithm surface for turning raw process graphs into processed graphs and effective sizes. The header is valuable because it documents the phases and formulas: weak-node pruning, overhead propagation, size aggregation, ownership coefficients, cumulative coefficients, and effective size computation. Biggest study risk is semantic complexity: multiple methods require specific traversal order and assume overlapping ownership behavior, so consumers must not reorder phases casually.
