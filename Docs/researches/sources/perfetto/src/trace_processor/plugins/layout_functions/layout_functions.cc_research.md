# Research: sources/perfetto/src/trace_processor/plugins/layout_functions/layout_functions.cc

Source group: `group-007531-775d179642b3`
Grouped report: `Docs/researches/groups/group-007531-775d179642b3_research.md`

## `sources/perfetto/src/trace_processor/plugins/layout_functions/layout_functions.cc`
Implements window function `INTERNAL_LAYOUT(ts, dur)` through `SlicePacker`, which greedily assigns the lowest available depth while freeing depths whose slices ended before the current timestamp. Key behaviors: rejects unsorted timestamps, requires `ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW` semantics by disallowing inverse calls and consecutive `Step` calls without `Value`, treats `dur==0` as instant and `dur==-1` as open-ended. Dependencies include SQLite window-function bindings, Perfetto status helpers, and plugin registration. Integration role: low-level layout primitive used by SQL to compute non-overlapping visual depths for slices. Risks/study notes: correctness assumes ordered input and a very specific window frame; misuse surfaces as runtime SQL errors rather than silent wrong output.
