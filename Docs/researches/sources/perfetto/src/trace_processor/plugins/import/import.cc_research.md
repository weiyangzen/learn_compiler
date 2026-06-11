# Research: sources/perfetto/src/trace_processor/plugins/import/import.cc

Source group: `group-007531-775d179642b3`
Grouped report: `Docs/researches/groups/group-007531-775d179642b3_research.md`

## `sources/perfetto/src/trace_processor/plugins/import/import.cc`
Implements SQL function `import(text)` by executing `INCLUDE PERFETTO MODULE <key>;` against the current `PerfettoSqlConnection`. It validates the argument is text, executes through `SqlSource::FromTraceProcessorImplementation`, and returns SQL void on success. Dependencies are SQLite function/value utilities, `PerfettoSqlConnection`, `Plugin`, and string helpers. Integration role: compatibility/user-facing convenience for loading Perfetto SQL modules from SQL. Risks/study notes: module name is interpolated into SQL text rather than separately bound, so safety relies on prior tokenization/SQL parser behavior around module names.
