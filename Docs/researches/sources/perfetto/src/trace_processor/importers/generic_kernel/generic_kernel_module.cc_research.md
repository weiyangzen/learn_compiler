# Research: sources/perfetto/src/trace_processor/importers/generic_kernel/generic_kernel_module.cc

Source group: `group-007510-471c5882fad0`
Grouped report: `Docs/researches/groups/group-007510-471c5882fad0_research.md`

## `sources/perfetto/src/trace_processor/importers/generic_kernel/generic_kernel_module.cc`
- Purpose: wires trace packet field numbers to `GenericKernelParser` entry points.
- Important symbols: constructor `RegisterForField(...)` calls and `ParseTracePacketData` switch.
- Dependencies: `TracePacket` pbzero decoder, `GenericKernelParser`, `ProtoImporterModule`.
- Integration role: dispatch layer between generic trace packet decoding and semantic parser logic.
- Risks: switch has no default logging/error path, so unknown registered field mismatches would silently do nothing; field registration must stay in sync with proto schema.
