# Research: sources/perfetto/python/perfetto/bigtrace/protos/perfetto/trace_processor/trace_processor_pb2.py

Source group: `group-007480-8eeea59c7773`
Grouped report: `Docs/researches/groups/group-007480-8eeea59c7773_research.md`

## `sources/perfetto/python/perfetto/bigtrace/protos/perfetto/trace_processor/trace_processor_pb2.py`
- Generated protobuf runtime for the main trace-processor RPC schema; imports descriptor protos, metatrace categories, and structured-query protos, then registers a large serialized schema.
- Core protocol type is `TraceProcessorRpc`, which multiplexes request/response/error method tags and method-specific payloads in two oneof groups: message `type` (`request`/`response`/`invalid_request`) and `args`/result payloads.
- Important messages/configuration: streaming container `TraceProcessorRpcStream`; query transport (`QueryArgs`, `QueryResult.CellsBatch`); metrics APIs; metatrace enable/disable APIs; reset/config knobs in `ResetTraceProcessorArgs`; SQL package registration; structured-query analysis APIs; `TraceProcessorApiVersion`.
- Risks/study notes: deprecated/reserved method numbers are preserved in the schema, suggesting ABI stability concerns; `CellsBatch` stores typed cell payloads in parallel arrays, so consumers must reconstruct rows carefully and respect `is_last_batch`.
