# Research: sources/perfetto/src/trace_processor/importers/proto/android_probes_module.cc

Source group: `group-007512-424ffba4f10e`
Grouped report: `Docs/researches/groups/group-007512-424ffba4f10e_research.md`

## `sources/perfetto/src/trace_processor/importers/proto/android_probes_module.cc`
- Purpose: high-level proto module for assorted Android probes, handling both normal packet parsing and special tokenization-time splitting/descriptor ingestion.
- Key symbols: field registration for battery, power rails, Android logs, packages/user lists, energy breakdowns, entity state, system properties, Bluetooth events, etc.; `TokenizePacket` special-cases untimestamped descriptors and multi-event packets; `ParseTracePacketData` dispatches to `AndroidProbesParser`.
- Dependencies/integration: coordinates `AndroidProbesTracker`, `AndroidProbesParser`, `BlobPacketWriter`, `ClockTracker`, import logs, and sorter stream.
- Risks/study notes: power rails and Android logs are rewritten into synthetic trace packets for proper per-event sorting; several descriptor packets are consumed at tokenization and never reach parse stage; correctness depends on clock conversion success.
