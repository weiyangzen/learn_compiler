# Research: sources/perfetto/python/perfetto/bigtrace/protos/perfetto/perfetto_sql/structured_query_pb2.py

Source group: `group-007480-8eeea59c7773`
Grouped report: `Docs/researches/groups/group-007480-8eeea59c7773_research.md`

## `sources/perfetto/python/perfetto/bigtrace/protos/perfetto/perfetto_sql/structured_query_pb2.py`
- Generated protobuf runtime for `PerfettoSqlStructuredQuery`; it validates protobuf runtime version `5.29.0` and registers the serialized descriptor into the default descriptor pool.
- Main schema models a structured SQL AST-like request: source oneof branches include `table`, `sql`, `simple_slices`, `inner_query`, `inner_query_id`, and `interval_intersect`; orthogonal clauses are `filters`, `group_by`, and `select_columns`.
- Important nested types: `Table`, `SimpleSlices`, `Sql`, `IntervalIntersect`, `Filter` with `Operator` enum, `GroupBy` with `Aggregate.Op`, and `SelectColumn`.
- Integration role: this is the wire-format contract consumed elsewhere by trace-processor RPCs for structured-query analysis. Risk/study note: generated code should not be hand-edited; semantic changes must happen in `structured_query.proto`, and oneof/source selection means callers must avoid setting conflicting source fields.
