# Research: sources/perfetto/src/trace_processor/importers/proto/metadata_module.cc

Source group: `group-007514-719d75394787`
Grouped report: `Docs/researches/groups/group-007514-719d75394787_research.md`

## `sources/perfetto/src/trace_processor/importers/proto/metadata_module.cc`
- Purpose: handles general metadata packets such as UI state, trace UUIDs, trace config text, and trigger/chrome-trigger slices.
- Key symbols: `TokenizePacket`, `ParseTracePacketData`, `ParseTrigger`, `ParseChromeTrigger`, `ParseTraceConfig`, `trace_trigger_packet_type_`.
- Dependencies/integration: interacts with `MetadataTracker`, `SliceTracker`, `FlowTracker`, `TrackTracker`, `StatsTracker`, `DescriptorPool`, and `protozero_to_text`.
- Risks/study notes: trigger handling is split between tokenization and parse because slice insertion must happen post-sort; clone-snapshot triggers override ordinary trace triggers in metadata/state; `ParseTraceUuid` duplicates tokenization logic but is not used in the visible code path.
