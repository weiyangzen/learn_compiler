# Research: sources/perfetto/src/trace_processor/importers/proto/protovm_incremental_tracing.cc

Source group: `group-007516-078a7a293bcb`
Grouped report: `Docs/researches/groups/group-007516-078a7a293bcb_research.md`

## `sources/perfetto/src/trace_processor/importers/proto/protovm_incremental_tracing.cc`
Implements ProtoVM-based incremental trace patching: `ProcessTraceProvenancePacket` maps producer IDs to sequence IDs, `ProcessProtoVmsPacket` instantiates `protovm::Vm` objects and binds them to producer sequences, and `TryProcessPatch` applies later packets as patches and, on success, synthesizes a replacement packet carrying serialized incremental state. Dependencies are `protovm::Vm`, `blob_packet_writer`, trace provenance / ProtoVms proto fields, and `ImportLogsTracker` stats for registration or abort failures. Integration role is early in `ProtoTraceReader::ParsePacket`, before ordinary parsing; main risks are silent no-op on non-abort VM failures, dynamic VM registration order dependence, and reliance on producer/sequence provenance being present and consistent.
