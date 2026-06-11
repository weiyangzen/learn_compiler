# Research: sources/perfetto/src/trace_processor/importers/generic_kernel/generic_kernel_module.h

Source group: `group-007510-471c5882fad0`
Grouped report: `Docs/researches/groups/group-007510-471c5882fad0_research.md`

## `sources/perfetto/src/trace_processor/importers/generic_kernel/generic_kernel_module.h`
- Purpose: declares `GenericKernelModule`.
- Important symbols: module constructor, overridden `ParseTracePacketData`, embedded `GenericKernelParser parser_`.
- Dependencies: parser types, parser header, proto importer module, trace packet decoder types.
- Integration role: importer-module interface boundary for generic-kernel packets.
- Risks: thin wrapper only; behavior is entirely parser-driven.
