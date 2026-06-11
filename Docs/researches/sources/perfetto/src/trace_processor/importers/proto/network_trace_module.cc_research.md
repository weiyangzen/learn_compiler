# Research: sources/perfetto/src/trace_processor/importers/proto/network_trace_module.cc

Source group: `group-007514-719d75394787`
Grouped report: `Docs/researches/groups/group-007514-719d75394787_research.md`

## `sources/perfetto/src/trace_processor/importers/proto/network_trace_module.cc`
- Purpose: tokenizes and parses Android network packet events, including de-interning/splitting packet bundles into sortable packet-level events and emitting network slice/table rows.
- Key symbols: `TokenizePacket`, `ParseGenericEvent`, `ParseNetworkPacketEvent`, `ParseNetworkPacketBundle`, `PushPacketBufferForSort`, `GetTcpFlagMask`, `GetIpProto`.
- Dependencies/integration: uses `PacketSequenceStateGeneration` interned lookup, `BlobPacketWriter`, sorter stream, `SliceTracker`, `TrackCompressor`, package list table, and `AndroidNetworkPacketsTable`.
- Risks/study notes: bundle packets with per-packet arrays are expanded into synthetic trace packets; aggregate bundles are forwarded as a single packet; parse errors and missing interned contexts increment dedicated stats; package-name resolution caches app ids lazily from `package_list_table`.
