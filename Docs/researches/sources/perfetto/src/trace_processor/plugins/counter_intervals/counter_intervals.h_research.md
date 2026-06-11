# Research: sources/perfetto/src/trace_processor/plugins/counter_intervals/counter_intervals.h

Source group: `group-007529-a193fe8a0faf`
Grouped report: `Docs/researches/groups/group-007529-a193fe8a0faf_research.md`

## `sources/perfetto/src/trace_processor/plugins/counter_intervals/counter_intervals.h`
Registration header for the counter-intervals plugin; includes only types needed by users of the registration surface. Comment says “interval intersect related functions,” which is slightly broader wording than the visible implementation. Study note: exposed surface is intentionally tiny despite the function returning a typed dataframe object internally.
