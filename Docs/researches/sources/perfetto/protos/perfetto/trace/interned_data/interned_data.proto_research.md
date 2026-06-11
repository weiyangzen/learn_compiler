# Research: sources/perfetto/protos/perfetto/trace/interned_data/interned_data.proto

Source group: `group-007476-df244e3ff851`
Grouped report: `Docs/researches/groups/group-007476-df244e3ff851_research.md`

## `sources/perfetto/protos/perfetto/trace/interned_data/interned_data.proto`
Central interning schema for packet-sequence-local deduplication. `InternedData` holds repeated tables for event categories/names, annotations, source locations, mappings/frames/callstacks, Vulkan keys, GPU contexts/specs/counters, kernel symbols, network packet context, V8 data, viewcapture strings, wakelock info, correlation ids, Android job names, and an extension range `1000-9999`. Risks are sequence-local invalidation on packet loss and strict stability requirements for field ids because many subsystems extend or depend on them.
