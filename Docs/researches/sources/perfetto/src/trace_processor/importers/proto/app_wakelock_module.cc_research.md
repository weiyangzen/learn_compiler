# Research: sources/perfetto/src/trace_processor/importers/proto/app_wakelock_module.cc

Source group: `group-007512-424ffba4f10e`
Grouped report: `Docs/researches/groups/group-007512-424ffba4f10e_research.md`

## `sources/perfetto/src/trace_processor/importers/proto/app_wakelock_module.cc`
- Purpose: tokenizes and parses app wakelock bundles, de-interning bundled events so acquire/release edges can be globally time-sorted and turned into slices.
- Key symbols: `TokenizePacket` walks `intern_id` and `encoded_ts` arrays, reconstructs real timestamps and acquire bit, looks up interned `AppWakelockInfo`, rewrites synthetic packets, and sorts them; `ParseWakelockBundle` pairs begin/end via hash cookie over wakelock attributes.
- Dependencies/integration: uses interned-data lookup from `PacketSequenceStateGeneration`, `BlobPacketWriter`, `TrackCompressor`, `SliceTracker`, and stats.
- Risks/study notes: pairing uses a Murmur-hashed composite instead of explicit cookie, so theoretical collisions exist; missing interned IDs increment stats and skip event; slice matching relies on acquire/release symmetry in data source.
