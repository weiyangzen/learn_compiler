# Research: sources/perfetto/python/perfetto/bigtrace_clickhouse/bigtrace_output_schema.py

Source group: `group-007480-8eeea59c7773`
Grouped report: `Docs/researches/groups/group-007480-8eeea59c7773_research.md`

## `sources/perfetto/python/perfetto/bigtrace_clickhouse/bigtrace_output_schema.py`
- Small executable script used by ClickHouse to derive a TVF output schema from a SQL query by running it through `TraceProcessor`.
- Important configuration: hard-coded `TraceProcessorConfig(bin_path="/var/lib/clickhouse/user_scripts/trace_processor_shell")`; for each stdin line, it queries, converts to pandas, and emits ClickHouse column definitions as `Tuple(int64_value Nullable(Int64), string_value Nullable(String), double_value Nullable(Float64))`.
- Dependencies are `perfetto.trace_processor.TraceProcessor`, `TraceProcessorConfig`, pandas support via `as_pandas_dataframe()`, and a ClickHouse convention of line-oriented stdin/stdout.
- Risks/study notes: a new `TraceProcessor` is created per input line; exceptions are printed as schema text; column names are interpolated directly into output, so correctness depends on upstream-safe names and ClickHouse parsing expectations.
