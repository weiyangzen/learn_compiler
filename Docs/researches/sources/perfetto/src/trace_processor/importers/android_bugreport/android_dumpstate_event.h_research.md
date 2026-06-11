# Research: sources/perfetto/src/trace_processor/importers/android_bugreport/android_dumpstate_event.h

Source group: `group-007501-c085c3be97d0`
Grouped report: `Docs/researches/groups/group-007501-c085c3be97d0_research.md`

## `sources/perfetto/src/trace_processor/importers/android_bugreport/android_dumpstate_event.h`
- Purpose: defines the sortable event payload emitted by Android dumpstate/battery-stats readers.
- Important symbols: `struct AndroidDumpstateEvent`, aligned to 8 bytes, with `EventType` enum and `std::string raw_event`.
- Dependencies: basic string/container includes and string-pool header, though most of the latter is not used in the visible struct.
- Integration role: compact transport object passed through `TraceSorter` streams before a later parser interprets `raw_event`.
- Risks: currently only `kBatteryStatsHistoryEvent` is defined beyond `kNull`, so expanding event coverage will require careful downstream parser updates. `raw_event` is opaque text, so parsing work is deferred and errors shift later in the pipeline.
- Study notes: comments document expected battery-history token shapes like `"+w=2"` or `"Pst=off"`, which helps interpret what downstream parsers must consume.
