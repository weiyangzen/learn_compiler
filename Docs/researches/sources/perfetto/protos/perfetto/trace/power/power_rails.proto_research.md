# Research: sources/perfetto/protos/perfetto/trace/power/power_rails.proto

Source group: `group-007477-011ef96044b2`
Grouped report: `Docs/researches/groups/group-007477-011ef96044b2_research.md`

## `sources/perfetto/protos/perfetto/trace/power/power_rails.proto`
Purpose: represents rail descriptors and sampled energy counters for hardware power rails. Important symbols: `RailDescriptor`, `EnergyData`, and `session_uuid` for correlating descriptor/index spaces. Integration role: `TracePacket.power_rails`. Risks/study: descriptor packets are session-scoped and expected near trace start; readers must key rail indices by `session_uuid`, not globally.
