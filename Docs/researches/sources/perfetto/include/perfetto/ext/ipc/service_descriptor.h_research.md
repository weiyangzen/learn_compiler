# Research: sources/perfetto/include/perfetto/ext/ipc/service_descriptor.h

Source group: `group-007462-9cd85271ead4`
Grouped report: `Docs/researches/groups/group-007462-9cd85271ead4_research.md`

## `sources/perfetto/include/perfetto/ext/ipc/service_descriptor.h`
Purpose: pure metadata structure describing IPC services and methods for runtime dispatch. Important symbols: `ServiceDescriptor`, nested `Method`, `DecoderFunc`, `InvokerFunc`, `service_name`, and `methods`. Dependencies/integration: consumed by both client and host sides to map names, decode protobuf payloads, and invoke typed implementations. Risks/study: method order is explicitly not stable across versions, so peers must translate by name rather than assuming matching numeric positions.
