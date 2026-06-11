# Research: sources/perfetto/ui/src/plugins/dev.perfetto.TraceProcessorTrack/counter_selection_aggregator.ts

Source group: `group-007602-821e758b5989`
Grouped report: `Docs/researches/groups/group-007602-821e758b5989_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.TraceProcessorTrack/counter_selection_aggregator.ts`
- Purpose: area-selection aggregation over counter tracks, producing summarized counter metrics in a temp Perfetto table.
- Important symbols: `CounterSelectionAggregator`, `probe(area)`, generated table id `counter_aggregation`, special-case SQL for single-track vs multi-track selections.
- Dependencies: `COUNTER_TRACK_KIND`, module `counters.intervals`, aggregation adapter types.
- Integration role: contributes a “Counters” aggregation tab for area selections in the trace UI.
- Risks: SQL is dynamically built with selected `trackIds`, area bounds, and duration. If selection duration is zero, rate/average expressions divide by zero. Multi-track path comment explicitly says it is slower and more general-purpose.
