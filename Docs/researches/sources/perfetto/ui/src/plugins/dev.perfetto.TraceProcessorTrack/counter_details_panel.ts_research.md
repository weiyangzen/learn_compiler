# Research: sources/perfetto/ui/src/plugins/dev.perfetto.TraceProcessorTrack/counter_details_panel.ts

Source group: `group-007602-821e758b5989`
Grouped report: `Docs/researches/groups/group-007602-821e758b5989_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.TraceProcessorTrack/counter_details_panel.ts`
- Purpose: details panel for counter samples, including value/delta/rate, duration to next sample, and args.
- Important symbols: `CounterDetailsPanel`; loader `loadCounterDetails`; helpers `counterValueExpression`, `counterDisplayUnit`, `getArgs`, `renderArguments`.
- Dependencies: `CounterTrack` SQL conventions (`id, ts, value, arg_set_id`), `DetailsShell`, `Timestamp`, `DurationWidget`, args SQL utilities.
- Integration role: used by `TraceProcessorCounterTrack.detailsPanel()` for all trace-processor counter tracks.
- Risks: loader assumes `sqlSource` query shape matches expected columns. `counter.iter(...)` is used without `valid()` guard; missing rows would likely throw through field access rather than return a graceful empty state.
