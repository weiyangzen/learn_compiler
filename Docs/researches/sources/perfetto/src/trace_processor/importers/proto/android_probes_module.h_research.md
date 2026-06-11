# Research: sources/perfetto/src/trace_processor/importers/proto/android_probes_module.h

Source group: `group-007512-424ffba4f10e`
Grouped report: `Docs/researches/groups/group-007512-424ffba4f10e_research.md`

## `sources/perfetto/src/trace_processor/importers/proto/android_probes_module.h`
- Purpose: declares Android probes proto module and its helper entrypoints for descriptor/package/user parsing.
- Key API: `TokenizePacket`, `ParseTracePacketData`, `ParseTraceConfig`, and descriptor/package helper methods.
- State: owns `AndroidProbesTracker`, `AndroidProbesParser`, and context pointer.
- Study notes: this module is the orchestration layer; fine-grained semantics live mostly in `AndroidProbesParser` and `AndroidProbesTracker`.
