# Research: sources/perfetto/src/trace_processor/plugins/metadata/metadata.cc

Source group: `group-007531-775d179642b3`
Grouped report: `Docs/researches/groups/group-007531-775d179642b3_research.md`

## `sources/perfetto/src/trace_processor/plugins/metadata/metadata.cc`
Implements four scalar lookup functions over `metadata_table`: `extract_metadata`, `extract_metadata_for_machine`, `extract_metadata_for_trace`, and `extract_exact_metadata`. `ReportValue` returns `str_value`, else `int_value`, else `NULL`; each function reuses a prebuilt filtered cursor in its context, sets filter values, executes, and returns the first matching row if any. Dependencies are generated metadata tables, `TraceStorage`, SQLite function/value/result bindings, and plugin registration. Integration role: efficient SQL-accessible metadata access without hand-written joins. Risks/study notes: multi-match semantics are “first row wins”; there is no visible ordering guarantee beyond cursor behavior.
