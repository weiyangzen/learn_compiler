# Research: sources/perfetto/src/trace_processor/plugins/create_intervals/create_intervals.cc

Source group: `group-007530-edb6853ffa9b`
Grouped report: `Docs/researches/groups/group-007530-edb6853ffa9b_research.md`

## `sources/perfetto/src/trace_processor/plugins/create_intervals/create_intervals.cc`
Implements `__intrinsic_interval_create`, which pairs each sorted start timestamp with the first strictly greater end timestamp using a linear two-pointer scan and returns a `Dataframe` with `ts` and `dur`. Important symbols are `perfetto_sql::SortedTimestamps`, `AdhocDataframeBuilder`, and plugin registration with a `StringPool`; risks are strict reliance on pre-sorted inputs and the fact that unmatched trailing starts are silently dropped.
