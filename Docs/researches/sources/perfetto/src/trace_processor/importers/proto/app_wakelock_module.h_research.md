# Research: sources/perfetto/src/trace_processor/importers/proto/app_wakelock_module.h

Source group: `group-007512-424ffba4f10e`
Grouped report: `Docs/researches/groups/group-007512-424ffba4f10e_research.md`

## `sources/perfetto/src/trace_processor/importers/proto/app_wakelock_module.h`
- Purpose: declares app wakelock proto module.
- Key API: `TokenizePacket`, `ParseTracePacketData`, private `ParseWakelockBundle`, and sorter push helper.
- State: context pointer plus interned arg-name IDs for wakelock metadata.
- Study notes: header emphasizes two-phase design: de-intern/tokenize first, then normal parse/slice creation.
