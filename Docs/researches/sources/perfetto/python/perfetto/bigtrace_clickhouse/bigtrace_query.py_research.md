# Research: sources/perfetto/python/perfetto/bigtrace_clickhouse/bigtrace_query.py

Source group: `group-007480-8eeea59c7773`
Grouped report: `Docs/researches/groups/group-007480-8eeea59c7773_research.md`

## `sources/perfetto/python/perfetto/bigtrace_clickhouse/bigtrace_query.py`
- Executable bridge from ClickHouse TVF input to Bigtrace orchestrator gRPC query streaming; it parses stdin rows, issues `stub.Query(...)`, and prints tab-separated result rows.
- Important symbols/config: `USING_MANUAL_OUTPUT_SCHEMA` toggle; `generate_for_udf_output_schema` maps values into generic `(int64,string,double)` tuples, while `generate_for_manual_output_schema` emits raw stringified values; env var `BIGTRACE_ORCHESTRATOR_ADDRESS` selects the server.
- Dependencies: `grpc`, generated orchestrator stubs/protos, and `QueryResultIterator` to reconstruct rows from repeated `QueryResult` batches.
- Risks/study notes: input parsing is brittle (`split("\t")`, manual `\n` stripping, ad hoc parsing of list-like trace strings); string values in UDF schema mode are quoted without escaping; a new gRPC channel is created for each input row.
