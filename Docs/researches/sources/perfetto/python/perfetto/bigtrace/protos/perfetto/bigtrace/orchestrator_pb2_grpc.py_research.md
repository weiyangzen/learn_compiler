# Research: sources/perfetto/python/perfetto/bigtrace/protos/perfetto/bigtrace/orchestrator_pb2_grpc.py

Source group: `group-007479-e00ce31cbe88`
Grouped report: `Docs/researches/groups/group-007479-e00ce31cbe88_research.md`

## `sources/perfetto/python/perfetto/bigtrace/protos/perfetto/bigtrace/orchestrator_pb2_grpc.py`
Purpose: generated gRPC client/server scaffolding for the Bigtrace orchestrator service.

Important symbols/configuration: version gate against `grpcio>=1.71.0`; defines `BigtraceOrchestratorStub`, `BigtraceOrchestratorServicer`, `add_*_to_server`, and experimental convenience class `BigtraceOrchestrator`. RPC shape is unary-stream `Query`.

Dependencies/integration: used directly by `bigtrace/api.py` for client calls.

Risks/study notes: strict runtime version enforcement can break environments with mismatched grpc packages. Generated server skeleton returns `UNIMPLEMENTED` until filled in elsewhere.
