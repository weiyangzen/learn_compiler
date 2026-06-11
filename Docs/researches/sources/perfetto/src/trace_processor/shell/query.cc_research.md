# Research: sources/perfetto/src/trace_processor/shell/query.cc

Source group: `group-007535-0c25da08347e`
Grouped report: `Docs/researches/groups/group-007535-0c25da08347e_research.md`

## `sources/perfetto/src/trace_processor/shell/query.cc`
Purpose: shared helpers for executing SQL, materializing results, printing CSV, and writing timing data.

Important symbols/configuration: `ExtractQueryResult` materializes `Iterator` output into strings, quoting strings and null markers; `PrintQueryResultAsCsv` writes a simple quoted-header CSV; `RunQueriesWithoutOutput` rejects statements that produce output; `RunQueriesAndPrintResult` enforces that only the final statement produces rows, materializes before timing ends, and prints CSV; `PrintPerfFile` writes load/run nanoseconds as `t_load,t_run`.

Dependencies/integration: called by query/summarize/interactive flows. Depends on `Iterator` metadata like `StatementCount()` and `StatementWithOutputCount()`.

Risks/study notes: CSV output is not escaped beyond surrounding quotes, so embedded quotes/commas/newlines in string values are risky; `ExtractQueryResult` logs column names to `stderr`, which is surprising for a pure helper.
