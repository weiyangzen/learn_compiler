# Research: sources/perfetto/src/trace_processor/plugins/pprof_functions/pprof_functions.cc

Source group: `group-007531-775d179642b3`
Grouped report: `Docs/researches/groups/group-007531-775d179642b3_research.md`

## `sources/perfetto/src/trace_processor/plugins/pprof_functions/pprof_functions.cc`
Implements aggregate `EXPERIMENTAL_PROFILE(...)`, which builds a serialized pprof-like profile blob from stack proto bytes plus optional sample type/unit/value triplets. `AggregateContext` validates sample-type metadata once, updates per-row sample values, decodes `protos::pbzero::Stack`, and feeds `GProfileBuilder`; `Final` emits the built proto bytes. Dependencies include `TraceProcessorContext`, `GProfileBuilder`, stack proto zero, SQLite aggregate utilities, and status helpers. Integration role: SQL-side profile export path for grouped stacks. Risks/study notes: argument convention is dense (`stack, type, units, value, ...`), malformed stack bytes fail aggregation, and comments note no cross-group builder caching.
