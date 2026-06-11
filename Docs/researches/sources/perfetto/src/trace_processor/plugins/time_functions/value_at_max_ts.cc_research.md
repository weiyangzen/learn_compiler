# Research: sources/perfetto/src/trace_processor/plugins/time_functions/value_at_max_ts.cc

Source group: `group-007532-f976937e91cb`
Grouped report: `Docs/researches/groups/group-007532-f976937e91cb_research.md`

## `sources/perfetto/src/trace_processor/plugins/time_functions/value_at_max_ts.cc`
Purpose: implements `VALUE_AT_MAX_TS(ts, value)`, an aggregate returning the value associated with the maximum timestamp. Important symbols: `ValueAtMaxTs::Step` and `Final`. Dependencies are raw SQLite aggregate context allocation and Perfetto result helpers. Integration role: useful for “latest sample per group” style aggregations without an explicit window function. Risks: first-row type decides allowed value type; release builds only validate types on first row, so mixed later types can slip until DCHECK builds; ties prefer the last seen row because comparison is `<=`; no null handling logic is present. Study notes: aggregate context memory is zero-initialized by SQLite, and empty groups return NULL.
