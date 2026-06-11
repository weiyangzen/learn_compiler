# Research: sources/perfetto/python/perfetto/bigtrace/protos/perfetto/bigtrace/orchestrator_pb2.py

Source group: `group-007479-e00ce31cbe88`
Grouped report: `Docs/researches/groups/group-007479-e00ce31cbe88_research.md`

## `sources/perfetto/python/perfetto/bigtrace/protos/perfetto/bigtrace/orchestrator_pb2.py`
Purpose: generated protobuf runtime for the Bigtrace orchestrator schema.

Important symbols/configuration: validates protobuf runtime version `5.29.0`, registers serialized descriptors, and defines `BigtraceQueryArgs`, `BigtraceQueryResponse`, and `BigtraceOrchestrator` service descriptor metadata. Imports `trace_processor_pb2.QueryResult`.

Dependencies/integration: used by `bigtrace/api.py` and grpc stub code. Message fields show `traces`, optional `sql_query`, optional `trace`, and repeated `result`.

Risks/study notes: generated file is not hand-maintained; runtime-version checks can fail if the installed protobuf package is too old/new relative to generated code.
