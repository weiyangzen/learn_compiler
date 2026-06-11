# Research: sources/perfetto/protos/perfetto/bigtrace/BUILD.gn

Source group: `group-007470-0be6f03702f3`
Grouped report: `Docs/researches/groups/group-007470-0be6f03702f3_research.md`

## `sources/perfetto/protos/perfetto/bigtrace/BUILD.gn`
- Purpose: GN targets for Bigtrace worker/orchestrator protobufs and optional gRPC bindings.
- Important configuration: `perfetto_proto_library("worker_@TYPE@")` and `("orchestrator_@TYPE@")` generate `lite` and `zero` variants from corresponding protos; gRPC targets are gated by `enable_perfetto_grpc`.
- Dependencies: `../trace_processor:@TYPE@` proto deps; `perfetto_grpc_library` when enabled.
- Integration role: build-system wiring for distributed trace-query services.
- Risks: gRPC artifacts only exist when the global feature flag is enabled.
