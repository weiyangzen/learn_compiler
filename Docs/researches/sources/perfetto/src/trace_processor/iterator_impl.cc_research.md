# Research: sources/perfetto/src/trace_processor/iterator_impl.cc

Source group: `group-007518-0005e3ff07e6`
Grouped report: `Docs/researches/groups/group-007518-0005e3ff07e6_research.md`

## `sources/perfetto/src/trace_processor/iterator_impl.cc`
Purpose: implements iterator lifecycle bookkeeping around SQL query execution, especially SQL stats timing.

Important symbols/configuration: destructor records query end time; `RecordFirstNextInSqlStats` timestamps the first `Next()` call; `Iterator` public wrapper forwards to `IteratorImpl`.

Dependencies/integration: touches `TraceProcessorImpl`, `TraceStorage` SQL stats, `PerfettoSqlConnection::ExecutionResult`, and wall-clock timing utilities.

Risks: SQL timing depends on iterator destruction and first `Next()` usage; abandoned iterators could skew stats until destruction.

Study notes: tiny file; most iterator semantics are in the header inline methods.
