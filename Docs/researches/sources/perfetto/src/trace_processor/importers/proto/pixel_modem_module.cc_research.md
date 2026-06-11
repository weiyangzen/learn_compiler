# Research: sources/perfetto/src/trace_processor/importers/proto/pixel_modem_module.cc

Source group: `group-007514-719d75394787`
Grouped report: `Docs/researches/groups/group-007514-719d75394787_research.md`

## `sources/perfetto/src/trace_processor/importers/proto/pixel_modem_module.cc`
- Purpose: tokenizes Pixel modem events, loads the Pigweed token database, explodes multi-event packets into individually sortable synthetic packets, then parses single events.
- Key symbols: `TokenizePacket`, `ParseTracePacketData`, `parser_.SetDatabase`, `parser_.ParseEvent`.
- Dependencies/integration: depends on `PixelModemParser`, `BlobPacketWriter`, sorter packet stream, and stats for negative timestamps.
- Risks/study notes: database packets are handled only at tokenization because they lack timestamps; event timestamps are stored as deltas and accumulated per packet; synthetic packets preserve the original packet timestamp separately for later arg extraction.
