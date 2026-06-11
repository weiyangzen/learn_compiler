# Research: sources/perfetto/python/perfetto/bigtrace/protos/perfetto/trace_processor/metatrace_categories_pb2.py

Source group: `group-007480-8eeea59c7773`
Grouped report: `Docs/researches/groups/group-007480-8eeea59c7773_research.md`

## `sources/perfetto/python/perfetto/bigtrace/protos/perfetto/trace_processor/metatrace_categories_pb2.py`
- Generated protobuf enum module for `MetatraceCategories`; registers a single enum descriptor after protobuf runtime version validation.
- Exposed categories are bitmask-like values: `QUERY_TIMELINE`, `QUERY_DETAILED`, `FUNCTION_CALL`, `DB`, `API_TIMELINE`, plus `NONE=0` and `ALL=0x1f`.
- Integration role: used by trace-processor RPCs to enable metatracing with selected categories.
- Risk/study note: because values are powers of two with `ALL` as a combined mask, consumers likely treat them as flags rather than mutually exclusive enum states.
