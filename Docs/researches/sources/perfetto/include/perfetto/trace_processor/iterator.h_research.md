# Research: sources/perfetto/include/perfetto/trace_processor/iterator.h

Source group: `group-007465-f0e78582ac54`
Grouped report: `Docs/researches/groups/group-007465-f0e78582ac54_research.md`

## `sources/perfetto/include/perfetto/trace_processor/iterator.h`
Public PIMPL iterator API for SQL query results from trace processor. Important methods are `Next`, `Get`, column metadata accessors, statement accounting helpers, `LastStatementSql`, and `Status`; internals are hidden behind `IteratorImpl`. Dependencies are `basic_types.h`, `status.h`, and `base/export.h`; integration role is the row-streaming interface returned by `TraceProcessor::ExecuteQuery`. Risk/study note: `Next()==false` is ambiguous between EOF and error until `Status()` is checked, and `SqlValue` string/bytes lifetimes follow iterator row lifetime rules from `basic_types.h`.
