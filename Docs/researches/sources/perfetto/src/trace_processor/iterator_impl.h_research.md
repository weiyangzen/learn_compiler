# Research: sources/perfetto/src/trace_processor/iterator_impl.h

Source group: `group-007518-0005e3ff07e6`
Grouped report: `Docs/researches/groups/group-007518-0005e3ff07e6_research.md`

## `sources/perfetto/src/trace_processor/iterator_impl.h`
Purpose: defines the concrete SQL result iterator backing the public `trace_processor::Iterator`.

Important symbols/configuration: inline `Next`, `Get`, `GetColumnName`, `Status`, `ColumnCount`, `StatementCount`, `StatementCountWithOutput`, `LastStatementSql`; `ScopedTraceProcessor` prevents double query-end recording across moves.

Dependencies/integration: directly uses SQLite C API for column decoding and `PerfettoSqlConnection` execution results.

Risks: `Get` assumes `result_.ok()` and mirrors SQLite dynamic typing; `Next` has non-obvious first-call semantics due to multi-statement support and preserved API compatibility.

Study notes: header comments explain why the iterator API is slightly awkward compared with standard C++ iterators.
